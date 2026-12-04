# Chapter 4. Implementing Task Control

Goal: manage task control, handlers and task errors in playbooks.

## Summary

- Loops repeat a task over a list of values (strings or dictionaries).
- Conditionals (`when`) run a task only if a condition is met.
- Handlers are special tasks that run at the end of the play, only if a task that changed something notified them.
- Error control: ignore a failure, force handlers to run after a failure, decide yourself when a task is failed or changed.
- Blocks group tasks and let you react to failure (`rescue`, `always`).

## 1. Writing Loops and Conditional Tasks

Loops:

- `loop` repeats one task for each item of a list. The current value is in the `item` variable.

```yaml
- name: Postfix and Dovecot are running
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
  loop:
    - postfix
    - dovecot
```

- The list can come from a variable: `loop: "{{ mail_services }}"`.
- List of dictionaries: use `item['name']`, `item['groups']`.

```yaml
- name: Users exist and are in the correct groups
  ansible.builtin.user:
    name: "{{ item['name'] }}"
    state: present
    groups: "{{ item['groups'] }}"
  loop:
    - name: jane
      groups: wheel
    - name: joe
      groups: root
```

- Old style (before 2.5): `with_items` (same as `loop`, but flattens lists of lists), `with_file`, `with_sequence`. Still common in old playbooks. Today use `loop`.
- `register` with a loop: the variable has a `results` list, one entry per item. Loop over it: `loop: "{{ echo_results['results'] }}"` and use `item['stdout']`.

Conditionals:

- `when` runs the task only if the condition is true, otherwise the task is skipped. It is a task key (same indent as `name` and the module), not a module argument.

```yaml
- name: httpd package is installed
  ansible.builtin.dnf:
    name: httpd
  when: run_my_task
```

- Boolean variable: write `true`/`false` without quotes. Since Ansible Core 2.12 a non-empty string like `"false"` counts as true. To be safe: `when: run_my_task | bool`.

| Operation | Example |
|---|---|
| equal / not equal | `ansible_facts['machine'] == "x86_64"`, `min_memory != 512` |
| less / greater (or equal) | `min_memory < 128`, `min_memory >= 512` |
| variable exists / not | `min_memory is defined`, `min_memory is not defined` |
| Boolean true / false | `memory_available`, `not memory_available` |
| value in a list | `ansible_facts['distribution'] in supported_distros` |

- Several conditions: `and`, `or`, parentheses. A list under `when` means `and`.

```yaml
when:
  - ansible_facts['distribution_version'] == "9.0"
  - ansible_facts['kernel'] == "5.14.0-70.13.1.el9_0.x86_64"
```

- Loop + `when`: the condition is checked for each item.

```yaml
- name: install mariadb-server if enough space on root
  ansible.builtin.dnf:
    name: mariadb-server
    state: latest
  loop: "{{ ansible_facts['mounts'] }}"
  when: item['mount'] == "/" and item['size_available'] > 300000000
```

- `when` with `register`: restart httpd only if postfix is running.

```yaml
- name: Get Postfix server status
  ansible.builtin.command: /usr/bin/systemctl is-active postfix
  register: result

- name: Restart Apache HTTPD based on Postfix status
  ansible.builtin.service:
    name: httpd
    state: restarted
  when: result.rc == 0
```

### Dev use

```yaml
- name: Create app users
  ansible.builtin.user:
    name: "{{ item }}"
  loop: "{{ app_users }}"
  when: ansible_facts['hostname'] is match("web.*")
```

- One task instead of many, and only on web hosts. Not from the course.

## 2. Implementing Handlers

- A handler is a task that runs only when another task notifies it with `notify`. A task notifies handlers only if it reports `changed` (not `ok`).
- Typical use: restart a service or reboot after a config change.

```yaml
tasks:
  - name: copy demo.example.conf configuration template
    ansible.builtin.template:
      src: /var/lib/templates/demo.example.conf.template
      dest: /etc/httpd/conf.d/demo.example.conf
    notify:
      - restart apache

handlers:
  - name: restart apache
    ansible.builtin.service:
      name: httpd
      state: restarted
```

- One task can notify several handlers (`notify` is a list).
- Handlers run after all other tasks of the play, in the order of the `handlers` section (not the order of `notify`).
- A handler runs once, even if many tasks notify it. No notification = it does not run.
- Use unique handler names (names are per play, a duplicate name means only one runs).
- Handlers are for extra actions after a change, not a replacement for normal tasks.

### Dev use

```yaml
notify: reload nginx
```

- Reload the web server only when the config really changed, so a repeated run does not restart anything. Not from the course.

## 3. Handling Task Failure

- By default a failed task stops the play for that host.
- `ignore_errors: true` on a task: keep going even if it fails.
- `force_handlers: true` on a play: handlers that were already notified still run even if a later task fails. (Without it, handlers do not run when the play fails.) It does not notify new handlers.

```yaml
- hosts: all
  force_handlers: true
  tasks:
    - name: a task which always notifies its handler
      ansible.builtin.command: /bin/true
      notify: restart the database

    - name: a task which fails because the package does not exist
      ansible.builtin.dnf:
        name: notapkg
        state: latest

  handlers:
    - name: restart the database
      ansible.builtin.service:
        name: mariadb
        state: restarted
```

- `failed_when`: you decide when a task counts as failed (for example by its output).

```yaml
- name: Run user creation script
  ansible.builtin.shell: /usr/local/bin/create_users.sh
  register: command_result
  failed_when: "'Password missing' in command_result.stdout"
```

- `ansible.builtin.fail` forces a failure with a clear message. Use it with `when`. It allows delayed failure: run cleanup tasks first.
- `changed_when`: you decide when a task counts as changed. `changed_when: false` = the task only reports `ok` or `failed` (good for checks like `httpd -t`). A condition notifies handlers only when it is true.

```yaml
- name: Validate httpd configuration
  ansible.builtin.command: httpd -t
  changed_when: false
  register: httpd_config_status
```

Blocks:

- `block` groups tasks. A `when` on the block applies to all tasks inside (and to `rescue` and `always`).
- `block`: main tasks. `rescue`: runs if a task in `block` fails. `always`: runs in any case.

```yaml
- name: Upgrade DB
  block:
    - name: upgrade the database
      ansible.builtin.shell:
        cmd: /usr/local/lib/upgrade-database
  rescue:
    - name: revert the database upgrade
      ansible.builtin.shell:
        cmd: /usr/local/lib/revert-database
  always:
    - name: always restart the database
      ansible.builtin.service:
        name: mariadb
        state: restarted
```

### Dev use

```yaml
block: ...        # run the migration
rescue: ...       # roll back if it fails
```

- Same idea as `try / catch / finally` in code. Not from the course.
