Common
======

This role is part of [mementomori](https://mementomori.social) ansible automation.
Sets up common server settings: user accounts, SSH public keys, SSH hardening,
passwordless sudo, basic packages, and a disk space heartbeat that alarms in
Better Stack when any local disk has under 1 GB free.

Requirements
------------

Public key files `pubkeys-rolle.pub` and `pubkeys-ikke.pub` in the playbook
`files/` directory.

Role Variables
--------------

- `common_diskspace_min_free_mb` (1024): free space every local disk needs.
- `common_diskspace_heartbeat`: Better Stack heartbeat token, read from
  `vault_diskspace_heartbeats[inventory_hostname]`. Empty skips the check.

Dependencies
------------

Example Playbook
----------------

    - hosts: all
      roles:
         - { role: common }

License
-------

BSD

Author Information
------------------

ilkka.tengvall@iki.fi
