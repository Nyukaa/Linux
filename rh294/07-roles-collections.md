# Chapter 7. Simplifying Playbooks with Roles and Ansible Content Collections

Goal: use Ansible Roles and Ansible Content Collections to develop playbooks faster and reuse Ansible code.

## Summary

- Roles help you reuse and share Ansible code.
- Ansible Content Collections distribute related roles, modules and plug-ins for projects and execution environments.
- `ansible-galaxy` manages roles and collections.
- Automation hub (cloud) gives Red Hat Certified Collections, supported by Red Hat and partners. Private automation hub distributes certified or your own collections on-premise.
- Ansible Galaxy = community roles and collections, not supported by Red Hat.
- System roles (`redhat.rhel_system_roles`, RPM `rhel-system-roles` or collection) configure RHEL subsystems the same way on many RHEL versions.
- A project lists needed roles and collections in `requirements.yml` and installs them with `ansible-galaxy`.

## 1. Describing Role Structure

- Role = tasks, variables, files, templates and other resources in a standard directory structure. Copy the directory to another project and call the role in a play.
- Roles take variables from the playbook, with defaults inside the role. Benefits: easy sharing, define a system type (web server, database), manageable big projects, parallel development.
- Sources of roles: your own, collections, automation hub, private hub, Ansible Galaxy, RPM `rhel-system-roles`.

```
user.example/
├── defaults/main.yml
├── files/
├── handlers/main.yml
├── meta/main.yml
├── README.md
├── tasks/main.yml
├── templates/
├── tests/ (inventory, test.yml)
└── vars/main.yml
```

| Directory | Content |
|---|---|
| `defaults` | default variable values, **lowest** precedence, meant to be overridden in plays |
| `vars` | role variable values, **high** precedence, internal use, not meant to be changed |
| `tasks` | main task list |
| `handlers` | handlers |
| `meta` | author, license, platforms, role dependencies |
| `files` / `templates` | static files / Jinja2 templates used by role tasks |
| `tests` | inventory and `test.yml` to test the role |

- Not every role has all directories.
- Define a variable in `vars/main.yml` **or** `defaults/main.yml`, not in both.
- No site-specific data or secrets (passwords, keys) inside a role. Pass them from the play (role variables or an Ansible Vault file).

Using a role in a play:

```yaml
- name: Run a role as a task
  hosts: remote.example.com
  tasks:
    - name: A task to import role2 here
      ansible.builtin.import_role:      # static; include_role = dynamic
        name: role2
      vars:
        var1: val1
```

- `import_role`: static (parsed at start). `when` and loops apply to **each** task of the role. Its handlers, defaults and vars are visible to the whole play (even earlier tasks).
- `include_role`: dynamic (at run time). `when` and loops apply to the include statement. Its vars and defaults are **not** exposed to the rest of the play.

`roles` section (older, still common):

```yaml
- name: A play with roles
  hosts: remote.example.com
  roles:
    - role: role1
    - role: role2
      var1: val1
```

- Roles run **before** the `tasks` section, even if `roles` is written after `tasks`. Good practice: avoid both sections in one play. If you need both, use `import_role` / `include_role` as tasks.
- Same role with exactly the same parameters runs only once. Use different parameters to run it again.
- `pre_tasks` run before roles (their handlers run before the roles). `post_tasks` run after tasks and their handlers. Rarely needed: prefer roles as tasks or several plays.

### Dev use

```yaml
- ansible.builtin.import_role:
    name: nginx
  vars:
    nginx_port: 8080
```

- Same idea as calling a function or importing a package with parameters. Not from the course.

References: Roles (Ansible documentation).

## 2. Creating Roles

Three steps: create the directory structure, define the content, use the role in a playbook.

- Ansible looks for roles in the `roles/` subdirectory next to the playbook.
- Create a skeleton (then delete what you do not need):

```bash
cd roles
ansible-galaxy role init my_new_role
```

- `README.md` = description, examples, non-Ansible requirements. An empty subdirectory is ignored. You can omit unused ones.
- Start with `tasks/main.yml`. Templates and files referenced by role tasks are taken from the role's own `templates/` and `files/`.

```yaml
# roles/motd/tasks/main.yml
- name: deliver motd file
  ansible.builtin.template:
    src: motd.j2
    dest: /etc/motd
    owner: root
    group: root
    mode: 0444
```

```jinja
# roles/motd/templates/motd.j2
This is the system {{ ansible_facts['hostname'] }}.
You can ask {{ system_owner }} for access.
```

```yaml
# roles/motd/defaults/main.yml
system_owner: user@host.example.com
```

Override a default (any of these wins over `defaults`):

```yaml
- name: use motd role playbook
  hosts: remote.example.com
  become: true
  roles:
    - role: motd
      system_owner: someone@host.example.com     # role parameter
```

- Defaults are overridden by: inventory variables, `group_vars`/`host_vars`, play `vars`, role parameters.
- `vars/` of a role is overridden only by few things: facts, `include_vars`, registered variables, role parameters. **Not** by inventory or play `vars`. Role parameters have very high precedence and win over everything above.

Dependencies (`meta/main.yml`):

```yaml
dependencies:
  - role: apache
    port: 8080
  - role: postgres
    dbname: serverlist
```

- A dependency role runs first. If called several times with the same attributes, it runs only once. `allow_duplicates: yes` in `meta/main.yml` changes this. Keep dependencies few.
- `galaxy_info` key in `meta/main.yml`: author, license, supported platforms.

Good practices:

- One role = one purpose. Each role in its own Git repository.
- Use variables to configure. No secrets in the role (non-sensitive defaults, secrets via Vault in the play).
- Keep `README.md` and `meta/main.yml` up to date. Test the role (integration and regression).
- Refactor an existing role instead of creating a role for every edge case.

### Dev use

```bash
ansible-galaxy role init my_new_role   # standard layout, like "npm init" or "cargo new"
```

- Not from the course.

References: Using Roles, Using Variables, Roles Good Practices for Ansible.

## 3. Deploying Roles from External Content Sources

- Get roles from a central source so every project has the current version: your Git repository, a tar archive on a website, or Ansible Galaxy (community, not reviewed or supported by Red Hat).
- Roles are more and more often packaged in collections (see next section). This section is about roles **not** in collections.
- `ansible-galaxy role` actions: `init`, `remove`, `list`, `search`, `info`, `install`.

`roles/requirements.yml` = dependency list for the project:

```yaml
# from Ansible Galaxy, latest version
- src: geerlingguy.redis

# from Galaxy, specific version, local name overridden
- src: geerlingguy.redis
  version: "1.5.0"
  name: redis_prod

# from a Git repository
- src: https://github.com/geerlingguy/ansible-role-nginx.git
  scm: git
  version: master
  name: nginx

# from a tar archive (http, https, file)
- src: file:///opt/local/roles/myrole.tar
  name: myrole
```

- `src` = Galaxy name or URL. `scm: git` is required for Git. `version` = branch, tag or commit hash (without it you get the latest). `name` overrides the local name.
- Always set `version` in production, or an incompatible upstream change can break your automation.

```bash
ansible-galaxy role install -r roles/requirements.yml -p roles
ansible-galaxy role list
ansible-galaxy role remove nginx
```

- Without `-p roles` the role goes to `~/.ansible/roles`, outside the project, and `ansible-navigator` (execution environment) cannot see it. Or set `roles_path = roles` in `[defaults]` of `ansible.cfg`.
- Automation controller installs roles from `roles/requirements.yml` automatically.

Ansible Galaxy (`galaxy.ansible.com`):

- Warning: not supported or audited by Red Hat, use at your own risk.
- Search results are sorted by Best Match score (quality, popularity, search terms). Downloads, watchers, forks and stars show how active a role is.
- Filters: platform (`EL` = RHEL and similar), tags (up to 20 per role, set by the author). Keyword search looks in README, name and description. Tag search matches only tags.

```bash
ansible-galaxy role search 'redis' --platforms EL
ansible-galaxy role search --author geerlingguy    # also --galaxy-tags
ansible-galaxy role info geerlingguy.redis
```

### Dev use

```yaml
- src: https://github.com/geerlingguy/ansible-role-nginx.git
  scm: git
  version: "3.2.0"
```

- Pin the version, like a lock file for dependencies. Not from the course.

References: ansible-galaxy (Ansible documentation).

## 4. Getting Roles and Modules from Content Collections

- Collection = related modules, roles and plug-ins. Updated independently from Ansible releases. Install only what you need, pick a version, pick a supported or community one.
- Examples: `redhat.insights` (register with Insights), `cisco.ios` (Cisco, maintained by Cisco), `community.crypto` (SSL/TLS certificates).
- Collections since Ansible Base 2.10 and Ansible Core 2.11 (most modules unbundled). AAP 2.2 execution environments use Ansible Core 2.13.
- Namespace = first part of the name: `community.*` (community), `redhat.*` (Red Hat), for example `redhat.satellite`.
- Always available: `ansible.builtin`. The default execution environment `ee-supported-rhel8` has more built in.
- Own collections are out of scope (course DO374).

Sources:

| Source | Notes |
|---|---|
| Automation hub (`console.redhat.com/ansible/automation-hub/`) | Red Hat Certified, supported by Red Hat and partners, needs an AAP subscription |
| Private automation hub | on-premise, included in AAP, can host your own collections |
| Ansible Galaxy (`galaxy.ansible.com`) | community, no support, not curated by Red Hat |
| Git repository or tar archive | local or remote (Git repo needs `galaxy.yml` or `MANIFEST.json`) |

```bash
ansible-galaxy collection install community.crypto -p collections
ansible-galaxy collection install /tmp/community-dns-1.2.0.tar.gz -p collections
ansible-galaxy collection install git@git.example.com:organization/repo_name.git -p collections
```

- Always use `-p collections`. Otherwise the collection goes to `~/.ansible/collections/`, which `ansible-navigator` does not load into the execution environment (only `ansible-playbook` sees it).
- The warning about the path not in `collections_paths` can be ignored: the project's `collections/` directory is checked first.
- Do not remove the two default directories from `collections_paths` (`~/.ansible/collections:/usr/share/ansible/collections`), or `ansible-navigator` cannot find the collections inside the execution environment.

`collections/requirements.yml`:

```yaml
---
collections:
  - name: community.crypto
  - name: ansible.posix
    version: 1.2.0
  - name: /tmp/community-dns-1.2.0.tar.gz
  - name: http://www.example.com/redhat-insights-1.0.5.tar.gz
  - name: git+https://github.com/ansible-collections/community.general.git
    version: main
```

```bash
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

- Specify versions when you can. `version` for Git = branch, tag or commit hash. Automation controller installs this file automatically.

Sources in `ansible.cfg` (searched in order; default is only Galaxy):

```ini
[galaxy]
server_list = automation_hub, galaxy

[galaxy_server.automation_hub]
url=https://console.redhat.com/api/automation-hub/
auth_url=https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/token

[galaxy_server.galaxy]
url=https://galaxy.ansible.com/
```

- Automation hub needs a token (generate it in the automation hub web UI), or `username` and `password`.
- Do not keep credentials in `ansible.cfg` (it can end up in version control). Use environment variables:

```bash
export ANSIBLE_GALAXY_SERVER_AUTOMATION_HUB_TOKEN='eyJh...'
```

Format: `ANSIBLE_GALAXY_SERVER_<SERVER_ID>_<KEY>`, both in uppercase.

Using collection content:

```bash
ansible-navigator collections           # list collections, select a line to see modules and roles
ansible-navigator doc community.mysql.mysql_user   # docs by FQCN
```

```yaml
- name: Ensure the operator1 database user is defined
  community.mysql.mysql_user:        # module from a collection
    name: operator1
    state: present

- name: Ensure the organizations exist
  ansible.builtin.include_role:      # role from a collection
    name: redhat.satellite.organizations
```

### Dev use

```yaml
collections:
  - name: community.crypto
    version: 2.15.0
```

- Same as `package.json` or `requirements.txt` for the project. Not from the course.

References: Ansible Automation Platform Certified Content, Using collections, Galaxy User Guide.

## 5. Reusing Content with System Roles

- System roles = Ansible roles for configuring RHEL components: time sync, network, firewall, tuning, logging, SELinux and more. The API is consistent across RHEL versions (for example `timesync` configures `chronyd` on RHEL 9 and `ntpd` on RHEL 6: no separate config files).
- Where from: collection `redhat.rhel_system_roles` (automation hub, AAP subscription) or RPM `rhel-system-roles` (RHEL 9, with RHEL support). Upstream: `fedora.linux_system_roles` from Galaxy, not supported.
- Most roles are "Fully Supported" (stable variable names). "Technology Preview" roles may change incompatibly: test your playbooks.
- Docs: `ansible-navigator`, the Customer Portal, or `/usr/share/doc/rhel-system-roles/` (README.md per role).

```yaml
# collections/requirements.yml
collections:
  - name: redhat.rhel_system_roles
```

```bash
ansible-galaxy collection install -p collections/ -r collections/requirements.yml
```

Example: `timesync` role. Variable `timesync_ntp_servers`: list with `hostname` and `iburst` (default `no`, usually set `yes`).

```yaml
# group_vars/webservers/timesync.yml
timesync_ntp_servers:
  - hostname: 0.rhel.pool.ntp.org
    iburst: yes
  - hostname: 1.rhel.pool.ntp.org
    iburst: yes
```

```yaml
- name: Time Synchronization Play
  hosts: webservers
  roles:
    - redhat.rhel_system_roles.timesync
```

- Better practice: settings in inventory variables (`group_vars`/`host_vars`), not in play `vars`. Role, playbook and settings stay separate. A host with new requirements goes to a new group with its own variables file.

Example: `selinux` role. It can set the mode, run `restorecon`, set Booleans, set file contexts persistently, set user mappings.

| Variable | Purpose |
|---|---|
| `selinux_state` | `enforcing`, `permissive`, `disabled` (not set = no change) |
| `selinux_booleans` | list: `name`, `state`, `persistent` |
| `selinux_fcontexts` | list: `target`, `setype`, `state` (like `semanage fcontext`) |
| `selinux_restore_dirs` | directories for `restorecon` |
| `selinux_ports` | list: `ports`, `setype`, `proto`, `state` |

- The role never reboots the host. If a reboot is needed, it sets `selinux_reboot_required: true` and fails. Handle it with block/rescue:

```yaml
- name: Apply SELinux role
  block:
    - ansible.builtin.include_role:
        name: redhat.rhel_system_roles.selinux
  rescue:
    - name: Check for failure for other reasons than required reboot
      ansible.builtin.fail:
      when: not selinux_reboot_required
    - name: Restart managed host
      ansible.builtin.reboot:
    - name: Reapply SELinux role to complete changes
      ansible.builtin.include_role:
        name: redhat.rhel_system_roles.selinux
```

System roles with Ansible Core only (no AAP subscription):

- `ansible-core` from RHEL 9 is supported only for system roles and Red Hat code. No `ansible-navigator`: use `ansible-playbook` (control node = execution environment). Only `ansible.builtin` is available by default.
- Register the control node with Subscription Manager, enable AppStream, install:

```bash
sudo dnf install rhel-system-roles
ansible-playbook playbook.yml        # similar to: ansible-navigator run -m stdout
```

- Collection is in `/usr/share/ansible/collections/ansible_collections/redhat/rhel_system_roles`. Roles are also in `/usr/share/ansible/roles` (names `rhel-system-roles.firewall`, `linux-system-roles.firewall`; these need `/usr/share/ansible/roles` in `roles_path`).
- With the RPM use the FQCN `redhat.rhel_system_roles.firewall` (not `fedora.linux_system_roles...`, it is not installed).
- Roles in the package (examples): `certificate`, `cockpit`, `crypto_policies`, `firewall`, `kdump`, `kernel_settings`, `logging`, `network`, `postfix`, `selinux`, `ssh`, `sshd`, `storage`, `timesync`, `vpn`.

### Dev use

```yaml
roles:
  - redhat.rhel_system_roles.timesync
```

- Ready, supported role instead of writing and maintaining your own chrony tasks. Not from the course.

References: Red Hat Enterprise Linux System Roles, Linux System Roles, Using Ansible in RHEL 9.
