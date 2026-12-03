# Chapter 3. Managing Variables and Facts
 
Goal: write playbooks with variables, and use facts to reference information about managed hosts.
 
## Summary
 
- Variables let you reuse values across the whole project. Set them for hosts and groups (inventory, `host_vars/`, `group_vars/`), or for plays and tasks (playbook or external files).
- Extra variables (`-e`) are set on the command line and win over all others.
- `register` captures the output of a task in a variable.
- Ansible Vault encrypts sensitive data (passwords, keys) used by playbooks.
- Facts are variables that Ansible discovers automatically on a managed host.
## 1. Managing Variables
 
- Variables store reusable values (users, packages, services, files). Names: start with a letter, then letters, digits and `_` (`web_server`, `file1`).
- Precedence (low to high): group vars in inventory, `group_vars/`, host vars in inventory, `host_vars/`, facts, play vars (`vars`, `vars_files`), task vars, extra vars (`-e`).
- Narrow scope wins over wide scope. Playbook wins over inventory. `-e` wins over everything.
```yaml
- hosts: all
  vars:
    user: joe
  vars_files:
    - vars/users.yml
  tasks:
    - name: Creates the user {{ user }}
      ansible.builtin.user:
        name: "{{ user }}"
```
 
- Use `{{ variable }}`. If a value starts with a variable, quotes are required (`"{{ user }}"`).
- Recommended: put host and group variables in `group_vars/` and `host_vars/` (file name = group or host name), not in the inventory file.
- Ansible looks for these directories next to the inventory and next to the playbook (playbook side wins).
```
project
├── ansible.cfg
├── group_vars/datacenters
├── host_vars/demo1.example.com
├── inventory
└── playbook.yml
```
 
```bash
ansible-navigator run main.yml -e "package=apache"   # extra variable, one-off override
```
 
- Dictionaries: `users.bjones.first_name` or `users['bjones']['first_name']`. Brackets are safer (dot style can clash with names like `copy`). Use one style in a project.
- `register` saves the output of a task into a variable:
```yaml
- name: Install the package
  ansible.builtin.dnf:
    name: httpd
    state: installed
  register: install_result
 
- ansible.builtin.debug:
    var: install_result
```
 
### Dev use
 
```yaml
# group_vars/production
app_port: 8080
```
 
- Same playbook, different settings per environment (like `.env` files). Not from the course.
## 2. Managing Secrets
 
- Ansible Vault encrypts any Ansible data file (inventory variables, `vars_files`, role variables). Tool: `ansible-vault`.
- AES256, symmetric (password = key). Not formally audited by a third party.
| Command | Use |
|---|---|
| `ansible-vault create file` | create a new encrypted file (editor: `vi`, change with `EDITOR`) |
| `ansible-vault view file` | show content without editing |
| `ansible-vault edit file` | edit (always rewrites the file, use `view` to only look) |
| `ansible-vault encrypt file...` | encrypt existing files (`--output=NEW` only with one file) |
| `ansible-vault decrypt file` | decrypt permanently |
| `ansible-vault rekey file...` | change the password |
 
Give the password when you run a playbook (without it: `ERROR! Attempting to decrypt but no vault secrets found`):
 
```bash
ansible-navigator run -m stdout --pae false site.yml --vault-id @prompt
ansible-navigator run -m stdout site.yml --vault-password-file=vault-pw-file
export ANSIBLE_VAULT_PASSWORD_FILE=vault-pw-file
```
 
- Interactive password needs `--pae false` (playbook artifacts off), or `ansible-navigator` hangs.
- The password file has one line. Protect it with file permissions.
- Several passwords: `--vault-id one@prompt --vault-id two@prompt`. `@prompt` = `default@prompt`. The matching ID is tried first.
Recommended layout: keep secrets in a separate file and encrypt only that file.
 
```
group_vars/webservers/vars
host_vars/demo.example.com/vars     # plain text
host_vars/demo.example.com/vault    # encrypted with ansible-vault
```
 
- Secret playbook variables can go into an encrypted file included with `vars_files` (playbook variables win over inventory variables).
### Dev use
 
```bash
ansible-vault encrypt host_vars/demo.example.com/vault   # safe to commit to git; keep the password file out of git
```
 
- Same idea as keeping `.env` secrets out of the repo. Not from the course.
## 3. Managing Facts
 
- Facts = variables that Ansible discovers on a managed host (host name, kernel, IP addresses, OS version, CPUs, memory, disks). Use them like normal variables in plays, conditionals and loops.
- Every play runs `ansible.builtin.setup` automatically before its first task (`Gathering Facts`).
- See all facts of a host:
```yaml
- name: Fact dump
  hosts: all
  tasks:
    - name: Print all facts
      ansible.builtin.debug:
        var: ansible_facts
```
 
| Fact | Variable |
|---|---|
| Short hostname | `ansible_facts['hostname']` |
| FQDN | `ansible_facts['fqdn']` |
| Main IPv4 address | `ansible_facts['default_ipv4']['address']` |
| Network interfaces | `ansible_facts['interfaces']` |
| DNS servers | `ansible_facts['dns']['nameservers']` |
| Kernel version | `ansible_facts['kernel']` |
 
- Dot style also works: `ansible_facts.default_ipv4.address`.
- Old naming (before 2.5): `ansible_hostname`, `ansible_fqdn` (facts injected as variables). Still works, but discouraged: facts have very high precedence and can collide with your variables. To turn it off: `inject_facts_as_vars = false` in `[defaults]` of `ansible.cfg` (default `true`).
Gathering control:
 
```yaml
- name: This play does not gather facts
  hosts: all
  gather_facts: false
  tasks:
    - name: Gather facts manually when needed
      ansible.builtin.setup:
 
    - name: Gather only hardware facts
      ansible.builtin.setup:
        gather_subset:
          - hardware     # "!hardware" = everything except hardware (quotes needed)
```
 
- `gather_facts: false` speeds up plays and reduces load, or helps when you must install prerequisites first.
Custom facts:
 
- Stored on the managed host in `/etc/ansible/facts.d/`. File or script name must end with `.fact`.
- Static file: INI or JSON (not YAML). Dynamic: executable script that prints JSON.
- They appear in `ansible_facts['ansible_local']`, grouped by file name.
```ini
# /etc/ansible/facts.d/custom.fact
[packages]
web_package = httpd
 
[users]
user1 = joe
```
 
```yaml
- ansible.builtin.debug:
    msg: "{{ ansible_facts['ansible_local']['custom']['packages']['web_package'] }}"   # httpd
```
 
- `ansible.builtin.set_fact` creates a shorter variable from another one (for the current host):
```yaml
- ansible.builtin.set_fact:
    custom_host: "{{ ansible_facts['ansible_local']['custom'] }}"
```
 
Magic variables (reserved names, do not define your own):
 
| Variable | Meaning |
|---|---|
| `hostvars` | variables of all managed hosts (facts only if already gathered for that host) |
| `group_names` | groups the current host belongs to |
| `groups` | all groups and hosts in the inventory |
| `inventory_hostname` | host name as written in the inventory (can differ from the hostname fact) |
 
```yaml
- ansible.builtin.debug:
    var: hostvars['demo2.example.com']['ansible_facts']['interfaces']
```
 
- Refresh facts at any time with the `setup` module (it slows the playbook).
### Dev use
 
```yaml
- ansible.builtin.debug:
    msg: "{{ ansible_facts['fqdn'] }} runs {{ ansible_facts['kernel'] }}"
```
 
- Quick check of what a host reports before writing a condition. Not from the course.
 