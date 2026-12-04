# Chapter 5. Deploying Files to Managed Hosts

Goal: deploy, manage and adjust files on hosts managed by Ansible.

## Summary

- File modules from `ansible.builtin` and `ansible.posix` cover most file tasks: create, copy, edit, remove, permissions and other attributes.
- Several modules can set the permissions (`mode`) and the SELinux context of a file.
- Jinja2 templates build files dynamically: variables and expressions are replaced with values when the template is rendered.
- Deploy a template with `ansible.builtin.template`.
- Jinja2 filters convert data from one format to another.

## 1. Modifying and Copying Files to Hosts

| Module | Purpose |
|---|---|
| `ansible.builtin.file` | create or remove files, directories, links. Set permissions, owner, SELinux context, timestamps |
| `ansible.builtin.copy` | copy a file from the control node to a managed host (can also set attributes) |
| `ansible.builtin.fetch` | the reverse: fetch files from managed hosts to the control node (tree by host name) |
| `ansible.builtin.lineinfile` | ensure one line is in a file, or replace a line (regex) |
| `ansible.builtin.blockinfile` | insert, update or remove a block of lines |
| `ansible.builtin.stat` | get file status (like `stat`), checksum, etc. |
| `ansible.posix.synchronize` | wrapper around `rsync` (needs `rsync` on both hosts) |
| `ansible.posix.patch` | apply patches with GNU patch |

```yaml
- name: Touch a file and set permissions
  ansible.builtin.file:
    path: /path/to/file
    owner: user1
    group: group1
    mode: 0640
    state: touch
```

```yaml
- name: SELinux type is set to samba_share_t
  ansible.builtin.file:
    path: /path/to/samba_file
    setype: samba_share_t
```

- `setype` works like `chcon` (not persistent in the policy). Persistent: role `redhat.rhel_system_roles.selinux` or module `community.general.sefcontext`.
- Attribute parameters are shared by several modules. Check with `ansible-navigator doc ansible.builtin.file`.

```yaml
- name: Copy a file to managed hosts
  ansible.builtin.copy:
    src: file
    dest: /path/to/file

- name: Retrieve SSH key from reference host
  ansible.builtin.fetch:
    src: "/home/{{ user }}/.ssh/id_rsa.pub"
    dest: "files/keys/{{ user }}.pub"

- name: Add a line of text to a file
  ansible.builtin.lineinfile:
    path: /path/to/file
    line: 'Add this line to the file'
    state: present

- name: Add additional lines to a file
  ansible.builtin.blockinfile:
    path: /path/to/file
    block: |
      First line in the additional block of text
      Second line in the additional block of text
    state: present

- name: Make sure a file does not exist on managed hosts
  ansible.builtin.file:
    path: /path/to/file
    state: absent

- name: synchronize local file to remote files
  ansible.posix.synchronize:
    src: file
    dest: /path/to/file
```

- `copy` has `force: true` by default (overwrites if the content differs). With `force: false` it copies only if the file does not exist.
- `blockinfile` adds marker comments (`# BEGIN ANSIBLE MANAGED BLOCK` / `# END ...`) so it stays idempotent. Change them with `marker`.
- Always write `state` explicitly (`present` or `absent`): the intent is clear and the default may change.

`stat` + `register`:

```yaml
- name: Verify the checksum of a file
  ansible.builtin.stat:
    path: /path/to/file
    checksum_algorithm: md5
  register: result

- ansible.builtin.debug:
    msg: "The checksum of the file is {{ result.stat.checksum }}"
```

- To see everything `stat` returns: register the result and print it with `debug` (`var: results`).

### Dev use

```yaml
- name: Config file exists with safe permissions
  ansible.builtin.file:
    path: /etc/myapp/app.conf
    owner: appuser
    mode: "0640"
    state: touch
```

- Quote `mode` (`"0640"`) so YAML does not turn it into a number. Not from the course.

## 2. Deploying Custom Files with Jinja2 Templates

- Templates are a more powerful way to manage files than `lineinfile` and `blockinfile`: one template, customized for each host with variables and facts.
- Ansible uses Jinja2 (the `{{ }}` you already use for variables).

| Delimiter | Use |
|---|---|
| `{{ EXPR }}` | print the result of a variable or expression |
| `{% EXPR %}` | control structures (`for`, `if`) |
| `{# COMMENT #}` | comment, not in the final file |

```jinja
{# /etc/hosts line #}
{{ ansible_facts['default_ipv4']['address'] }}    {{ ansible_facts['hostname'] }}
```

- Keep templates in the `templates/` directory of the project, usually with `.j2` extension (not required).
- Variables come from the `vars` of the playbook, from inventory, or from facts.

```yaml
tasks:
  - name: template render
    ansible.builtin.template:
      src: /tmp/j2-template.j2
      dest: /tmp/dest-config-file.txt
```

- `template` can set `owner`, `group`, `mode`, SELinux context, and has `validate` (run a command, like `visudo -c`, to check the file before putting it in place).
- Put `{{ ansible_managed }}` at the top of a template as a "do not edit by hand" comment. Value is set in `ansible.cfg`: `ansible_managed = Ansible managed`.

Loops and conditionals work **in templates only, not in playbooks**:

```jinja
{% for myuser in users if not myuser == "root" %}
User number {{ loop.index }} - {{ myuser }}
{% endfor %}

{% if finished %}
{{ result }}
{% endif %}
```

- `loop.index` = current iteration number, starts at 1.
- `groups['myhosts']` = all hosts of a group. Example: build `/etc/hosts` from facts of all hosts.

```jinja
{% for host in groups['all'] %}
{{ hostvars[host]['ansible_facts']['default_ipv4']['address'] }} {{ hostvars[host]['ansible_facts']['fqdn'] }} {{ hostvars[host]['ansible_facts']['hostname'] }}
{% endfor %}
```

- The play needs `gather_facts: true` for this.

Filters change the format of a value:

```jinja
{{ output | to_json }}
{{ output | to_yaml }}
{{ output | to_nice_json }}
{{ output | to_nice_yaml }}
{{ output | from_json }}
{{ output | from_yaml }}
```

- `to_*` write data as JSON or YAML (`nice` = human-readable). `from_*` read a JSON or YAML string.

### Dev use

```jinja
server_name {{ ansible_facts['fqdn'] }};
listen {{ app_port }};
```

- One nginx config template for every server, host-specific values filled in automatically. Not from the course.
