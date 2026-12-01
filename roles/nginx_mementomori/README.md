nginx_mementomori
=================

Applies the nginx configuration changes that the mementomori.social server
administrator needs on top of the stock Ubuntu nginx install. The values were
derived by diffing a pristine nginx package configuration directory against
the live `/etc/nginx` on the old server.

The role assumes nginx is installed and deliberately leaves every byte-identical
file (`fastcgi.conf`, `fastcgi_params`, `koi-utf`, `koi-win`, `mime.types`,
`proxy_params`, `scgi_params`, `uwsgi_params`, `win-utf`, snippets, and the
`modules-enabled` symlinks) as shipped by the package. Only the actually touched
lines in `nginx.conf` are edited, and the few new files added by the admin are
installed.

Changes implemented
-------------------

`/etc/nginx/nginx.conf` (edited by a single `lineinfile` task looping over the
`nginx_mementomori_tunables` list).


New files installed:

- `/etc/nginx/conf.d/diagnostic-log.conf` — JSONL access log recording
  `$upstream_cache_status` and timings for non-cache-hit requests.
- `/etc/logrotate.d/nginx-diagnostic` — daily rotation for `diag.jsonl`,
  which the stock nginx `*.log` rule does not match.
- `/etc/fstab` bind mount of `nginx_mementomori_log_dir` (default
  `/data/log/nginx`) over `/var/log/nginx`, so access logs (about 4 GB a day)
  live on the data disk. Set it to `""` to keep them on the root disk.
- `/etc/nginx/conf.d/static-asset-ratelimit.conf` — `staticassets` limit_req
  zone used to opt static asset locations out of the `flood` rate limit.
- `/etc/nginx/snippets/stub-status.conf` — `/stub_status` location for
  monitoring.
- `/etc/nginx/sites-available/mastodon` and `sites-available/rolle` — the
  deployed virtual hosts, copied byte-identical from the live server
  (`files/sites-available/`), with `sites-enabled` symlinks to each.

Systemd timers replacing the old server crontab (`nginx_mementomori_timers`):

- `mementomori-certbot-renew` — Let's Encrypt renew, every 12h,
  `*-*-* 00,12:00:00`

Each timer installs a `<name>.service` (oneshot) plus a `<name>.timer`.
`output: discard` reproduces the old `>/dev/null 2>&1`; `output: journal`
reproduces `2>&1`. Set `enabled: false` on any entry to skip it.

nginx-ultimate-bad-bot-blocker
------------------------------

`tasks/install-bot-blocker.yml` (run only when
`nginx_mementomori_bot_blocker_enabled`, default `true`) installs the blocker:

- the `install-ngxblocker`, `setup-ngxblocker` and `update-ngxblocker` scripts
  into `/usr/local/sbin/`
- `conf.d/globalblacklist.conf` and `conf.d/botblocker-nginx-settings.conf`
- the eight `bots.d/*.conf` rule files

It downloads the same files the upstream installer fetches and deliberately
does **not** touch the vhosts: the Mastodon and rolle sites include the
blocker from inside their `server` blocks (see `roles/nginx`), so adding the
includes here would duplicate the shared `limit_req`/`limit_conn` zones.

Let's Encrypt (Cloudflare DNS-01)
---------------------------------

`tasks/letsencrypt.yml` (run only when
`nginx_mementomori_letsencrypt_enabled`, default `true`) is invoked **before**
the nginx service is started, so the vhosts (see `roles/nginx`) always find
valid certs at `/etc/letsencrypt/live/<name>/`. Cloudflare DNS-01 is used
because, unlike webroot, it does not need a running web server.

- installs `certbot` and `python3-certbot-dns-cloudflare`
- writes the API token to `/etc/letsencrypt/cloudflare.ini` (mode `0600`)
- writes `/etc/letsencrypt/cli.ini` matching the live server
- issues the certificates in `nginx_mementomori_letsencrypt_certs` only when
  `/etc/letsencrypt/live/<name>/fullchain.pem` does not exist yet; existing
  certs are left for the `mementomori-certbot-renew` timer.

Credentials come from the vault (add them to `secrets/vault.yml`):

    vault_nginx_letsencrypt_email: admin@example.com
    vault_nginx_cloudflare_api_token: abc123

The token needs Cloudflare permission `Zone:DNS:Edit`. Set
`nginx_mementomori_letsencrypt_enabled: false` to skip entirely — do this in
tests/containers so the live production certificates are never touched. When
letsencrypt is skipped together with `skip_in_tests`, the role generates
self-signed placeholder certificates at the same `/etc/letsencrypt/live/<name>/`
paths so `nginx -t` can still validate the virtual hosts.

Cloudflare proxy
----------------

`mementomori.social` and `www` are served through Cloudflare's proxy
(`nginx_mementomori_cloudflare_proxy: true`), so visitors far from Helsinki
connect to a nearby Cloudflare server. `rolle` stays DNS only.
`/etc/nginx/conf.d/cloudflare-realip.conf` takes the client address from
`CF-Connecting-IP` for requests coming from Cloudflare's ranges, so logs and
Mastodon's rate limits see real visitors. Update its ranges from
https://www.cloudflare.com/ips/ if Cloudflare adds new ones.

The zone also has a Configuration Rule (no challenges, no HTML rewrites) and a
Cache Rule (bypass) for these two hosts, set in the Cloudflare dashboard.

To turn the proxy off, set `nginx_mementomori_cloudflare_proxy: false` and run:

    ansible-playbook mastodon-0.mementomori.social.yml --tags cf

Virtual hosts
-------------

`/etc/nginx/sites-available/mastodon` (the main Mastodon server, including the
www and media redirect servers) and `sites-available/rolle` are deployed as
static files from `files/sites-available/`, byte-identical to the live server,
and symlinked into `sites-enabled`. The `mastodon` vhost receives the bot
blocker includes (`bots.d/ddos.conf`, `bots.d/blockbots.conf`) and the
`staticassets` rate-limit zone defined in
`conf.d/static-asset-ratelimit.conf`, both installed by this role.

Deliberately out of scope
-------------------------

- `bots.d/*`, `conf.d/botblocker-nginx-settings.conf` and
  `conf.d/globalblacklist.conf` come from nginx-ultimate-bad-bot-blocker and
  are managed by the `mementomori-update-ngxblocker` timer; this role only
  performs the initial install.
- The whitespace-only additions in `sites-available/default` are not
  functional and are not replicated.

Requirements
------------

nginx comes from the nginx.org mainline repository, which ships security
fixes the same day, while Ubuntu's package can lag for days. The package is
held (`apt-mark hold nginx`), so `update-host.yml` never upgrades it. Only
this role does, with service restarts held (`/usr/sbin/policy-rc.d` and
`NEEDRESTART_SUSPEND=1`) until `nginx -t` passes.

The brotli modules are built by hand for the installed nginx version, from
[ngx_brotli](https://github.com/google/ngx_brotli), and loaded from
`/etc/nginx/modules-enabled/50-mod-http-brotli.conf`. A stamp file
`/usr/lib/nginx/modules/brotli-<version>.built` marks the version they were
built for, so they are rebuilt whenever nginx changes. The role also deletes
any hardcoded `load_module ...ngx_http_brotli...;` lines in `nginx.conf`.

A fresh nginx.org install comes with a `nginx.conf` that has no
`sites-enabled` or `modules-enabled`. The role then installs
`files/nginx.conf`, the production one.

Testing
-------

Use a systemd-enabled container image to exercise the timers and the nginx
service (the unprivileged Debian image in the repo's molecule scenario cannot
run systemd):

    podman run -d --name ngx-test --network pasta \
        docker.io/jomrr/molecule-ubuntu:26.04 /sbin/init

Then point an ad-hoc inventory at it with
`ansible_connection=containers.podman.podman` and run the role. The role
builds brotli in the container, so `nginx -t` validates cleanly. Note the 26.04 stock
config uses `server_tokens build; # comment` instead of the commented-out
`# server_tokens off;` found on 22.04 — the role handles both.

Role Variables
--------------

See `defaults/main.yml`. All tuned values can be overridden; the defaults
mirror what the server admin configured.

Dependencies
------------

None.

Example Playbook
----------------

    - hosts: nginx
      roles:
         - { role: nginx_mementomori }

License
-------

BSD

Author Information
------------------

ilkka.tengvall@iki.fi
