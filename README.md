# The Best and Practical Ansible Course on This Planet 🌍

**Learn Ansible from zero, one problem at a time.**

Most tutorials show you the final playbook. This course starts with the simplest thing that could work, shows where it breaks, and then introduces the concept that fixes it.

> **The situation → the problem → the solution → hands-on → what is still missing**

## 👤 Who is this for?

- Beginners who have never written a playbook
- Junior DevOps engineers and Linux system administrators
- Anyone who copies YAML and wants to understand why it is written that way

**You should know:** basic Linux commands. You need a control machine (Linux, macOS or WSL) and at least one Linux server or virtual machine.

## ✨ What makes it different

- **Concepts appear only when needed.** The inventory grows from a bare IP address to names, groups and group variables.
- **Commands and syntax are broken down** piece by piece.
- **A YAML class built for Ansible:** spaces, dictionaries, lists, parents and children.
- **One continuing story:** a small team website that grows from a single task into a role.

## 🗺️ Course map

| Chapter | Topic | You will learn |
| --- | --- | --- |
| 0 | Why Ansible? | Idempotency, agentless design, installation, a VirtualBox lab |
| 1 | Inventory | Hosts, groups, group variables, `ansible.cfg`, INI and YAML formats |
| 2 | SSH | Keys, `ssh-keygen`, ed25519, AWS `.pem` files, host key checking |
| 3 | Ad-hoc commands | Command syntax, modules, `command` vs `shell` |
| 4 | Playbooks | YAML, plays and tasks, templates, handlers, loops, conditions, error handling, tags, `ansible-lint` |
| 5 | Variables | `group_vars`, `host_vars`, precedence, scope, magic variables, Vault |
| 6 | Roles | Turning a long playbook into reusable parts |
| 7 | Collections | Extra modules, `requirements.yml`, finding modules, plugins |
| 8 | Dynamic inventory | Discovering AWS EC2 servers by tags |

The course ends with a **rebuild-it-from-zero challenge**.

## 🚀 How to study

1. Read the problem and try to guess the solution.
2. Type every command and playbook yourself.
3. Break something on purpose and read the error.
4. Run each playbook twice and check what changes the second time.
5. Finish the challenge without looking at the notes.

## ⚠️ Before you run anything

- Use **lab servers only**. Some examples replace the default nginx site, change the firewall or reboot a machine.
- IP addresses, usernames, key names and regions are **placeholders**. Replace them with your own.
- AWS resources can cost money. Terminate them when you finish.
- Never commit private keys, `.pem` files, cloud credentials or unencrypted passwords.

## 📌 Scope

This course covers Ansible concepts. Larger projects such as Node.js, Nexus, Docker, Terraform, Kubernetes and Jenkins integration are not included, and are a good next step.

The examples are written mainly for Ubuntu. Please test them in your own environment.

## 🤝 Contributing

Found a mistake or a confusing explanation? Open an issue or send a pull request. Say which chapter it is in and what you expected.

---

⭐ If this course helped you understand the *why* behind Ansible, give the repository a star.
