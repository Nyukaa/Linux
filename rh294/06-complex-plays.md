# Chapter 6. Managing Complex Plays and Playbooks

Goal: write playbooks for larger, more complex plays and playbooks.

## Summary

- Host patterns select the managed hosts that a play targets. A list of several patterns can go in the `hosts` directive.
- `import_playbook` brings external plays into a playbook (top level only).
- `import_tasks` and `include_tasks` bring external task files into a play.
- Import = static, processed when the playbook is parsed. Include = dynamic, processed when the play reaches it.

## 1. Selecting Hosts with Host Patterns

- A host pattern in `hosts` says where a play runs. Simplest form: a host name or a group name from the inventory.
- It is easier to pick hosts with good patterns and inventory groups than with complex conditionals on tasks.
- Example inventory for this section:

```ini
web.example.com
data.example.com

[lab]
labhost1.example.com
labhost2.example.com

[test]
test1.example.com
test2.example.com

[datacenter1]
labhost1.example.com
test1.example.com

[datacenter2]
labhost2.example.com
test2.example.com

[datacenter:children]
datacenter1
datacenter2

[new]
192.168.2.1
192.168.2.2
```

| Pattern | Matches |
|---|---|
| `labhost1.example.com` | one managed host |
| `192.168.2.1` | one host by IP (only if the IP is written in the inventory) |
| `lab` | all hosts of a group |
| `all` or `'*'` | every host in the inventory |
| `ungrouped` | hosts that are in no group (`web`, `data`) |
| `'*.example.com'` | names ending with `.example.com` |
| `'192.168.2.*'` | names starting with `192.168.2.` |
| `'datacenter*'` | names starting with `datacenter` |
| `lab,datacenter1` | any of the items (list) |
| `lab,&datacenter1` | in `lab` AND in `datacenter1` |
| `datacenter,!test2.example.com` | in `datacenter`, except `test2` |
| `all,!datacenter1` | everything except group `datacenter1` |

- An IP address works in a pattern only if it is explicitly in the inventory (DNS is not used for this).
- Alias for an IP: set `ansible_host: 192.168.2.1` in `host_vars/host.example`. Then use `host.example` in patterns.
- Wildcards match host names and group names together, and do not tell DNS names, IPs and groups apart. `'data*'` matches `data.example.com` and also the groups `datacenter1` and `datacenter2` (so their hosts too).
- Characters like `*`, `!`, `&` have meaning for the shell and YAML: put such patterns in single quotes (`hosts: '!test1.example.com,development'`).
- Separator: comma is preferred (needed for IPv6 names). Colon `:` is the old form, you may see it in old examples.
- `Gathering Facts` runs on all matching hosts first. A host that fails there is removed from the play.

```yaml
- name: Test host patterns
  hosts: lab,&datacenter1     # only labhost1.example.com
  tasks: ...
```

### Dev use

```yaml
hosts: 'web*,!web_old'
```

- Run a deploy play on all web servers except one old one, without extra `when` conditions. Not from the course.

References: Patterns: targeting hosts and groups, How to build your inventory (Ansible documentation).

## 2. Including and Importing Files

- Large playbooks can be split into smaller files. Easier to read and reuse in other projects.
- Include = dynamic: processed during the run, when Ansible reaches it.
- Import = static: processed when the playbook is parsed, before the run starts.

Importing playbooks:

- `ansible.builtin.import_playbook` imports a file with plays. Top level of a playbook only, never inside a play. Imported playbooks run in order.

```yaml
- name: Prepare the web server
  ansible.builtin.import_playbook: web.yml

- name: Prepare the database server
  ansible.builtin.import_playbook: db.yml
```

- You can mix your own plays with imported playbooks. They run in the order written.

Task files:

- A task file has a flat list of tasks (no play, no `hosts`).

```yaml
---
- name: Install the httpd package
  ansible.builtin.dnf:
    name: httpd
    state: latest

- name: Start the httpd service
  ansible.builtin.service:
    name: httpd
    state: started
```

```yaml
- name: Install web server
  hosts: webservers
  tasks:
    - name: Import webserver tasks
      ansible.builtin.import_tasks: webserver_tasks.yml   # static
    - name: Include webserver tasks
      ansible.builtin.include_tasks: webserver_tasks.yml  # dynamic
```

| | `import_tasks` | `include_tasks` |
|---|---|---|
| Processed | when the playbook is parsed | when the play reaches it |
| `when` on it | applied to **each** imported task | decides **whether** the include happens (included tasks run normally) |
| `--list-tasks` | shows the individual tasks | shows only the include task, not the tasks in the file |
| `--start-at-task` | works | cannot start at a task inside an included file |

- `import_tasks`: no loops. If a variable gives the file name, it cannot be a host or group inventory variable.
- `include_tasks`: `notify` cannot trigger a handler that is in the included file. A handler in the main playbook can be notified, and then all tasks of the included file run.
- Old `ansible.builtin.include` is deprecated (replaced in Ansible 2.4 by `include_tasks`, `import_tasks`, `import_playbook`). Do not use it in new playbooks.

Use cases:

- Split server setup into task files: users, packages, services, privileges, shared file system, hardening, updates, monitoring agent.
- Different teams (developers, admins, DBAs) each write their own task file.
- Tasks for a special server or group only: include them by a condition or for one host group.
- Keep task files in a dedicated directory (for example `tasks/`) and import or include from there.

Variables make files reusable (generic task files):

```yaml
---
- name: Install the {{ package }} package
  ansible.builtin.dnf:
    name: "{{ package }}"
    state: latest

- name: Start the {{ service }} service
  ansible.builtin.service:
    name: "{{ service }}"
    enabled: true
    state: started
```

```yaml
tasks:
  - name: Import task file and set variables
    ansible.builtin.import_tasks: task.yml
    vars:
      package: httpd
      service: httpd

- name: Import play file and set the variable
  ansible.builtin.import_playbook: play.yml
  vars:
    package: mariadb
```

- The variables from `vars` are available to the tasks and plays from the external file.

### Dev use

```yaml
- ansible.builtin.import_playbook: site-web.yml
- ansible.builtin.import_playbook: site-db.yml
```

- Short `site.yml` that imports one playbook per layer. Same idea as splitting code into modules. Not from the course.

References: Including and Importing, Creating Reusable Playbooks, Conditionals (Ansible documentation).
