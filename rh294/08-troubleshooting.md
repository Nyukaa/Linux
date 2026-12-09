# Chapter 8. Troubleshooting Ansible

Goal: troubleshoot playbooks and managed hosts.

## Summary

- `ansible-navigator` saves playbook artifacts (JSON files) for each run. Review them with `ansible-navigator replay`.
- `ansible.builtin.debug` shows extra information during a run (for example the value of a variable).
- `-v` ... `-vvvv` on `ansible-navigator run` increases output verbosity.
- `--check` shows the changes that modules would make, without applying them.

## 1. Troubleshooting Playbooks

Reading the output:

- `PLAY` header, then a `TASK` header per task. Under each task: host name and result (`ok`, `fatal`, `changed`, `skipping`).
- `PLAY RECAP` counts task results per host: `ok`, `changed`, `unreachable`, `failed`, `skipped`, `rescued`, `ignored`.

| Option | Output |
|---|---|
| `-v` | output data |
| `-vv` | output and input data |
| `-vvv` | + connections to managed hosts |
| `-vvvv` | + scripts run on remote hosts and the user running them |

Debug module:

```yaml
- name: Display free memory
  ansible.builtin.debug:
    msg: "Free memory for this system is {{ ansible_facts['memfree_mb'] }}"

- name: Display the "output" variable
  ansible.builtin.debug:
    var: output
    verbosity: 2
```

- `verbosity: 2` = the task runs only with `-vv` or more (default `0`).

Checks before and during a run:

```bash
ansible-navigator run -m stdout playbook.yml --syntax-check                 # syntax only, no run
ansible-navigator run -m stdout playbook.yml --step --pae false             # ask before each task: y / n / c (continue)
ansible-navigator run -m stdout playbook.yml --start-at-task "Ensure {{ web_service }} is started"
ansible-navigator run playbook.yml --list-tasks                             # task names
```

- `--step` asks for input, so artifacts must be off (`--pae false`) and mode must be `stdout`.

Good practices (easier debugging):

- Short, clear names for plays and tasks. Comments for extra notes.
- Vertical layout of task attributes. Consistent indentation: spaces, not tabs (set the editor to insert spaces).
- Keep it simple, use only the features you need.
- Unofficial guide: Good Practices for Ansible.

`ansible-lint` (Technology Preview in AAP 2.2):

```bash
ansible-lint site.yml
```

- Uses predefined rules. Example findings: trailing spaces and blank lines (`yaml`), no FQCN (`fqcn-builtins`: use `ansible.builtin.package`). A finding is not always an error, but may point to one.
- Config: `.ansible-lint` or `.config/ansible-lint.yml`. `warn_list` = failures become warnings, `skip_list` = skip the rule.
- Syntax errors are reported like in `--syntax-check`.
- Runs with the software on your workstation, not in the execution environment. `ansible-navigator lint` (experimental) needs `ansible-lint` inside a custom execution environment. Assumes Ansible Core 2.13, not Ansible 2.9 playbooks.

Playbook artifacts and logs:

- `ansible-navigator` creates a JSON artifact for each run by default: `NAME-artifact-TIMESTAMP.json` (for example `site-artifact-2022-07-22T20:00:04.019343+00:00.json`). Use for review, troubleshooting, compliance.

```bash
ansible-navigator replay site-artifact-2022-07-22T20:00:04.019343+00:00.json          # interactive
ansible-navigator replay site-artifact-2022-07-22T20:00:04.019343+00:00.json -m stdout # print like a new run
```

- In interactive replay: `:0` opens the play (results per host and task), `:2` opens one host's task result, and so on. Facts from a successful `Gathering Facts` are visible there (no extra `debug` task needed).
- Example from the course: the task failed because the package `ansible-doc` is not in the host's repositories (the replay showed the error message).
- Turn artifacts off if: they may contain sensitive data, you need interactive input (password), you do not want files in the project.

```yaml
ansible-navigator:
  playbook-artifact:
    enable: false
```

- Text log: `log_path` in `[defaults]` of `ansible.cfg`, or `$ANSIBLE_LOG_PATH` (the variable wins). Works with `ansible-playbook` too. For logs in `/var/log`, configure `logrotate`.

### Dev use

```bash
ansible-navigator run -m stdout site.yml --syntax-check && ansible-lint site.yml
```

- Check syntax and style before pushing, for example in CI. Not from the course.

References: Configuring Ansible, `ansible.builtin.debug` module, Tips and tricks, Good Practices for Ansible, Ansible Lint documentation.

## 2. Troubleshooting Ansible Managed Hosts

Connection problems:

| Error | Cause and fix |
|---|---|
| `UNREACHABLE! ... Permission denied (publickey,...)` | wrong `remote_user` for your credentials, or the right user but no or wrong key or password. Check `remote_user` in `ansible.cfg` and the play, and that the key is in `authorized_keys` |
| Connects to the wrong address | wrong `ansible_host` value (it overrides the inventory name) |
| `FAILED! "Missing sudo password"` | `become` set, but `sudo` needs a password (or `sudo` is not configured). Check `become`, `become_user` (default `root`) and the password |
| `The module failed to execute correctly, you probably need to set the interpreter` | no Python interpreter found on the managed host |

- `ansible_host`: use a different address or DNS name for connecting while the inventory keeps a readable name. Set in `host_vars` or in the inventory: `web4.phx.example.com ansible_host=192.0.2.4`.
- `ansible-navigator` runs as `root` inside the execution environment, but that root uses the SSH keys of the user who started it. This can confuse debugging of `remote_user` and `become` (`ansible-playbook` runs as the workstation user).
- Ansible looks for Python on each Linux host when the first module runs.

Check mode:

```bash
ansible-navigator run -m stdout playbook.yml --check            # smoke test: no changes
ansible-navigator run -m stdout playbook.yml --check --diff     # also show changes to template files
```

- If a module does not support check mode, no predicted changes are shown, but it also does nothing.
- Conditionals can break `--check` (a condition may depend on an earlier task that did not really run).
- Task keyword `check_mode: true` = always check mode. `check_mode: false` = always runs normally, even with `--check` (use it for tasks that only gather facts or set variables). So `--check` does not guarantee that nothing changes: read the playbook and roles.
- Magic variable `ansible_check_mode` is `true` when running in check mode. Old `always_run: true` became `check_mode: false` (Ansible 2.6+).

Modules for testing:

```yaml
- ansible.builtin.uri:                       # check a REST API
    url: http://api.myapp.example.com
    return_content: true
  register: apiresponse
- ansible.builtin.fail:
    msg: 'version was not provided'
  when: "'version' not in apiresponse.content"

- ansible.builtin.script: scripts/check_free_memory --min 2G   # run a script, fails on nonzero exit code

- ansible.builtin.stat:                      # does the file exist? (no failure if missing)
    path: /var/run/app.lock
  register: lock
- ansible.builtin.assert:                    # like fail, but with a list of conditions
    that:
      - not lock['stat']['exists']
    fail_msg: 'The application is running'   # also success_msg
```

- `script`: the script must exist in the project, it is copied and run on the managed hosts.
- `stat`: if the file is missing, `lock['stat']['exists']` is `false`.

Ad hoc commands (one-off tasks, no playbook):

```bash
ansible host-pattern -m module [-a 'module arguments'] [-i inventory]
ansible demohost -m ansible.builtin.ping
ansible demohost -m ansible.builtin.ping --become     # also tests privilege escalation
ansible demohost -m ansible.builtin.command -a 'df'
ansible demohost -m ansible.builtin.command -a 'free -m'
```

- Ad hoc commands do **not** run in an execution environment. They use Ansible installed on the workstation: `sudo dnf install ansible-core` (only `ansible.builtin` modules, other collections must be installed separately).
- Without `-m` the default module is `ansible.builtin.command`. Better to always give `-m`.
- Use ad hoc commands for quick tests and troubleshooting only. For repeated work, write a playbook.

### Dev use

```bash
ansible all -m ansible.builtin.ping    # can Ansible reach every host (SSH, Python, user)?
```

- First check when a playbook fails at `Gathering Facts`. Not from the course.

References: Check Mode ("Dry Run"), Testing Strategies (Ansible documentation).
