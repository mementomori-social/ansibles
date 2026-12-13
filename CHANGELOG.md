### 1.9.1: 2026-12-13

* Lower search index rebuild concurrency

### 1.9.0: 2026-12-01

* Move nginx logs to the data disk
* Add disk space heartbeat to every host

### 1.8.2: 2026-11-22

* Fix diagnostic log reopening after rotation

### 1.8.1: 2026-11-18

* Remove delaycompress from nginx log rotation
* Fix nginx log reopening after rotation

### 1.8.0: 2026-11-18

* Change nginx to nginx.org mainline, build brotli

### 1.7.2: 2026-11-09

* Fix streaming redirect breaking Elk and masto.js
* Add Forwarded header clearing from prod

### 1.7.1: 2026-10-20

* Fix dev files ignored on fork branches, Ref: MEM-15
* Fix Vite live reload through nginx, Ref: MEM-15

### 1.7.0: 2026-10-18

* Add Cloudflare proxy for mementomori.social, Ref: MEM-74
* Fix Molecule apt 404 on stale package lists, Ref: MEM-51

### 1.6.1: 2026-10-14

* Change dev CI to Ubuntu 26.04, Ref: MEM-15

### 1.6.0: 2026-10-14

* Add Fedora to dev setup, Ref: MEM-15

### 1.5.1: 2026-10-12

* Run dev setup on any branch, Ref: MEM-15

### 1.5.0: 2026-10-12

* Change dev setup to Podman, Ref: MEM-15

### 1.4.1: 2026-10-12

* Fix dev setup picking a wrong fork branch

### 1.4.0: 2026-10-12

* Add dev environment setup, Ref: MEM-15
* Add GitHub releases from the changelog

### 1.3.1: 2026-10-11

* Mastodon role points at the 2026-10-11 fork branch
* Fix diagnostic log filling the disk
* Add starship prompt and bash for mastodon
* Keep room for one full dump on the backup disk
* Add dev environment pointer to README

### 1.3.0: 2026-10-03

* Fix Elasticsearch health check and hide its password
* Tune the kernel for Mastodon hosts
* Add monit for web, nginx and Valkey
* Add FediFetcher dependencies, Ref: MEM-55
* Add log shipping to Better Stack
* Fix Mastodon services not starting when enabled
* Add IPv6 for HTTPS, Ref: MEM-66
* Fix nginx not serving assets from the Mastodon home
* Fix health checks and run them every minute
* Add database disk space alert
* Add Molecule tests to GitHub CI, Ref: MEM-51
* Add Elasticsearch disk space alert, Ref: MEM-69
* Tune PostgreSQL for speed, Ref: MEM-71
* Add faster Ruby build, Ref: MEM-70
* Add the Mastodon list page
* Change upgrade scripts to 1.6.1
* Fix missing preview card images
* Change search reindex to weekly
* Fix dead job flush timer
* Remove duplicate media cleanup timers
* Fix package installs failing on stale package lists
* Fix private network route winning over the public one
* Fix monit restarting web every few hours
* Fix preview card refetch stopping on upload timeouts
* Add root password for the UpCloud web console

### 1.2.0: 2026-09-20

* Add Netdata monitoring on every host, Ref: MEM-22
* Change playbooks to one per server, Ref: MEM-21
* Change common and WireGuard into roles
* Change PostgreSQL settings into role defaults
* Tune Valkey for Mastodon, Ref: MEM-32
* Change Mastodon host build to not start services
* Add data volume and public interface to mastodon-0, Ref: MEM-60
* Change internal addresses into one place
* Fix reaching UpCloud hosts over the internal network
* Add per-host SSH listen address
* Add Cloudflare DNS updates, Ref: MEM-59
* Fix Yarn install waiting for input
* Fix assets not building on new hosts, Ref: MEM-12
* Add the Finnish users list, Ref: MEM-55
* Add Mastodon restart when its settings change
* Fix Molecule role dependencies
* Change README to name the Mastodon instance
* Fix search scope, Ref: MEM-31
* Add back invite-only signups and username blocking
* Fix fork compare URL

### 1.1.1: 2026-09-15

* Mastodon role points at the 2026-09-15 fork branch

### 1.1.0: 2026-09-13

* Lint config and CI workflow, Ref: MEM-50
* Search index cron logs and stops on error, Ref: MEM-31
* Search index cron uses rbenv Ruby, Ref: MEM-31
* Mastodon role points at the live fork branch, Ref: MEM-33
* Build badge in README, Ref: MEM-50
* Search index script uses the correct live path, Ref: MEM-12

### 1.0.0: 2026-09-06

* Server domain in create playbooks is mementomori.social, Ref: MEM-5
* Elasticsearch role, Ref: MEM-13
* Tune task no longer rewrites keys that share a prefix, Ref: MEM-14
* Elastic create uses STARTER-4xCPU-16GB and blank data disks, Ref: MEM-31
* Roles create a filesystem on data disks before mounting, Ref: MEM-13
* Data disks are created separately and attached by UUID, Ref: MEM-31
