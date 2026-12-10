# Chapter 9. Automating Linux Administration Tasks

Goal: Automate common Linux system administration tasks with Ansible.

## Summary

- `yum_repository` configures a repo; `rpm_key` installs its GPG key.
- `user` and `group` create users and groups.
- `known_hosts` manages SSH host keys; `ansible.posix.authorized_key` manages authorized keys.
- `cron` = recurring jobs; `ansible.posix.at` = one-off jobs.
- `redhat.rhel_system_roles`: `storage` (LVM, file systems, swap) and `network` (interfaces, connections).

## 1. Software and Subscriptions

- `ansible.builtin.dnf`: `state: present | absent | latest`.
- Pass a **list** to `name` to install many packages in one transaction. A `loop` does one transaction per package (slower).
- Groups use `@`: `'@Development Tools'`. Package modules also use `@`: `'@perl:5.26/minimal'`.
- `package_facts` fills `ansible_facts['packages']`.
- Other managers: `apt` (Debian/Ubuntu), `win_package` (Windows), generic `package` (auto-detects, fewer features, package names differ per OS).
- Subscriptions: `subscription-manager` CLI, or the `redhat.rhel_system_roles.rhc` role (`rhc_state`, `rhc_auth`, `rhc_insights`, `rhc_repositories`). Protect passwords with Vault.
- Repos: `yum_repository` (`file`, `name`, `baseurl`, `gpgcheck`) + `rpm_key` for the GPG key. For repos shipped as an RPM (EPEL), use `dnf`.

| Ansible | dnf |
|---|---|
| `state: present` | `dnf install` |
| `state: latest` | `dnf upgrade` |
| `name: '*'`, `state: latest` | `dnf upgrade` (all) |
| `state: absent` | `dnf remove` |

```yaml
- name: Install web packages in one transaction
  ansible.builtin.dnf:
    name: [httpd, mod_ssl, httpd-tools]
    state: present
```

## 2. Users and Authentication

- `user`: only `name` is required. Common: `shell`, `groups` + `append: true`, `group` (primary), `home`, `uid`, `system`, `create_home`, `state`.
- Without `append: true`, `groups` **overwrites** supplementary groups.
- `password` needs a **hashed** value.
- `generate_ssh_key: true` makes a key (`ssh_key_bits`, `ssh_key_file`); existing key is kept unless `force: true`.
- `group`: `name`, `gid`, `system`, `state`.
- `known_hosts`: `path`, `name`, `key` (format `host[,IP] ssh-rsa KEY`). Use `lookup('ansible.builtin.file', ...)` to load a key from the project.
- `ansible.posix.authorized_key`: `user`, `key`, `state`.
- Sudo without password: `lineinfile` into `/etc/sudoers.d/<name>`, with `validate: /usr/sbin/visudo -cf %s`. Group lines start with `%`.

```yaml
- name: Add SSH key for user1
  ansible.posix.authorized_key:
    user: user1
    state: present
    key: "{{ lookup('ansible.builtin.file', 'files/user1/id_rsa.pub') }}"
```

## 3. Boot Process and Scheduled Processes

- `ansible.posix.at`: `command`, `count` + `units`, `script_file`, `unique`, `state`.
- `ansible.builtin.cron`: `name` is required (also used to find the job). Fields `minute/hour/day/month/weekday` default to `*`. `user`, `job`, `cron_file` (relative path = `/etc/cron.d`).
- Never use `cron_file` for `/etc/crontab`.
- Timers: `systemd` module with `enabled` / `state`.
- `service` = generic (systemd, SysV, ...); `systemd` = systemd only, extra options (`daemon_reload`).
- Default boot target: no module, use `command` with `systemctl get-default` (`changed_when: false`) and `set-default` (with `when` for idempotency).
- `ansible.builtin.reboot`: reboots and waits for the host. Options: `reboot_timeout` (default 600 s), `pre_reboot_delay`, `msg`, `test_command` (default `whoami`).

```yaml
- name: Backup home every Friday 16:00
  ansible.builtin.cron:
    name: Backup my home directory
    user: testing
    job: /home/testing/bin/backup-home-dir
    minute: "0"
    hour: "16"
    weekday: "5"
```

## 4. Storage

- Mount: `ansible.posix.mount` (`path`, `src`, `fstype`, `opts`, `state`: `mounted`, `unmounted`, `present`, `absent`, `remounted`).
- `redhat.rhel_system_roles.storage` supports only whole-device file systems and LVM on **unpartitioned** disks.
- Whole disk: `storage_volumes` (`name`, `type: disk`, `disks` with exactly one device, `fs_type`, `mount_point`).
- LVM: `storage_pools` (`name`, `type: lvm`, `disks`, `volumes` with `name`, `size`, `fs_type`, `mount_point`, `state`).
- Bigger `size` on an existing volume = the LV and file system grow (if the VG has space).
- Swap: a volume with `fs_type: swap` (role adds it to `/etc/fstab` and enables it).
- Without the role: `community.general.parted` / `filesystem` (unsupported by Red Hat) or `command` with `creates:` for idempotency. Careful: data loss.
- Storage facts:

| Fact | Content |
|---|---|
| `ansible_facts['devices']` | disks, partitions, size, sectors |
| `ansible_facts['device_links']` | links per device (multipath) |
| `ansible_facts['mounts']` | list: `mount`, `device`, `fstype`, `size_total`, `size_available`, ... |

```yaml
- name: LVM with one volume
  hosts: webservers
  roles:
    - name: redhat.rhel_system_roles.storage
      storage_pools:
        - name: vg01
          type: lvm
          disks: [/dev/vdb]
          volumes:
            - name: lvol01
              size: 128m
              mount_point: /data
              fs_type: xfs
              state: present
```

## 5. Network Configuration

- `redhat.rhel_system_roles.network` uses two variables: `network_provider` (`nm` by default; `initscripts` only for RHEL 6) and `network_connections` (list).
- Connection options: `name`, `type` (ethernet, bridge, bond, vlan, ...), `state` (`up` / `down`), `persistent_state` (`present` / `absent`), `autoconnect`, `mac`, `interface_name`, `zone`, `ip`.
- `ip` options: `address` (list), `gateway4/6`, `dns`, `dhcp4`, `auto6`.
- Delete a connection: `state: down` + `persistent_state: absent`.
- Modules: `hostname` (does not touch `/etc/hosts`), `ansible.posix.firewalld` (`service`, `port`, `zone`, `interface`, `permanent`, `immediate`, `state`).
- Network facts: `interfaces`, `<NIC>` (e.g. `eth0`), `dns`, `domain`, `all_ipv4_addresses`, `all_ipv6_addresses`, `fqdn`, `hostname`, `nodename`. `inventory_hostname` is the name from the inventory.

```yaml
- name: Static IP
  hosts: webservers
  vars:
    network_connections:
      - name: ens4
        type: ethernet
        ip:
          address:
            - 172.25.250.30/24
  roles:
    - redhat.rhel_system_roles.network
```

### Dev use

Not from the course. Prepare a dev server: a user with your SSH key and a few tools.

```yaml
- name: Dev box setup
  hosts: devservers
  become: true
  tasks:
    - name: Create dev user
      ansible.builtin.user:
        name: dev
        groups: wheel
        append: true

    - name: Add my SSH key
      ansible.posix.authorized_key:
        user: dev
        key: "{{ lookup('ansible.builtin.file', '~/.ssh/id_ed25519.pub') }}"

    - name: Install tools
      ansible.builtin.dnf:
        name: [git, podman, make]
        state: present
```

References: man `dnf(8)`, `subscription-manager(8)`; module docs via `ansible-navigator doc <module>`; RHEL System Roles docs.
