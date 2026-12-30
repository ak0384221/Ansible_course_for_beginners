# Ansible Revision Course and Playbook YAML Masterclass

For Ayaan · the concept lessons of the Nana DevOps Bootcamp Ansible module, projects left out

## The journey

We start with one server and no Ansible knowledge. Every new idea appears only when the previous step causes a problem. Each step follows the same pattern: the problem, the solution, the syntax, and what still hurts.

## Chapter 0: Why Ansible at all?

**The problem.** You have one new server and need nginx on it. You do it by hand:

```bash
ssh ubuntu@203.0.113.10
sudo apt update
sudo apt install -y nginx
```

- `ssh ubuntu@203.0.113.10` logs in as user `ubuntu` on that address.
- `sudo` runs a command as root.
- `apt update` refreshes the package list.
- `apt install -y nginx` installs nginx. `-y` answers yes to the prompt.

Fine for one server. For twenty, you repeat it twenty times, forget a step on number seven, and nobody knows what was done.

**First idea: a shell script.** It records the steps, but you must write the looping, the error handling and the “is this already done?” checks yourself.

**Solution: Ansible.** You describe the result you want, and it checks each server and does only what is missing. This property is called **idempotency**. It works over SSH, so nothing Ansible-specific is installed on the servers.

Install it on your own machine (the **control node**). The servers (**managed nodes**) only need SSH and Python.

```bash
sudo apt install pipx
pipx ensurepath
pipx install --include-deps ansible
ansible --version
```

- `sudo apt install pipx` installs a tool that keeps Python programs isolated.
- `pipx ensurepath` adds its program folder to your `PATH`. Open a new terminal after it.
- `pipx install --include-deps ansible` installs Ansible and exposes its commands, including `ansible-playbook`.
- `ansible --version` confirms the install and shows which config file is in use.

### No cloud account? Build a lab with VirtualBox

**The situation.** You need servers to practise on.

**The problem.** Cloud servers can cost money, and practising on your own laptop’s system can break it.

**Solution:** virtual machines, which are computers running inside your computer.

1. Install VirtualBox and create a VM from the Ubuntu Server ISO. Tick the option to install the OpenSSH server.
2. In the VM’s network settings choose **Bridged Adapter**, so it gets its own address on your network.
3. Inside the VM, run `ip a` and note the address.
4. From your machine, copy your key with `ssh-copy-id user@address`.

For more servers, make a full clone with new MAC addresses. Then, on the clone, give it its own SSH host keys and name:

```bash
sudo rm /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo hostnamectl set-hostname web2
```

- The first line deletes the copied host keys.
- `ssh-keygen -A` creates new ones.
- `hostnamectl set-hostname` renames the machine.

Run these from the VM’s own console. Use the VM’s address and user wherever these notes show `203.0.113.10` and `ubuntu`.

## Chapter 1: The inventory, built one problem at a time

Ansible must know which servers to work on. That list is the **inventory**.

### Step 1: just an IP address

Create a file named `hosts`:

```ini
203.0.113.10
```

That is a complete, valid inventory. Test it:

```bash
ansible all -i hosts -m ping
```

- `ansible` runs a single task.
- `all` means every host in the inventory.
- `-i hosts` says which inventory file to read.
- `-m ping` runs the `ping` module, which checks that Ansible can log in and use Python. It is not a network ping.

**What goes wrong:** you will likely see `UNREACHABLE` with `Permission denied`. Ansible tried to log in with your local username and default key. It does not know the server’s user or your key.

### Step 2: add arguments beside the IP

```ini
203.0.113.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

- `ansible_user=ubuntu` is the login name (`ec2-user` on Amazon Linux).
- `ansible_ssh_private_key_file=...` is the private key to use.
- The format is `address key=value key=value`, separated by spaces.

If SSH complains that the key file is too open, run `chmod 400 ~/.ssh/my-key.pem`, which makes it readable by you only. The server’s firewall must also allow port 22 from your machine.

**What still hurts:** `203.0.113.10` tells a human nothing. Is it the web server or the database?

### Step 3: give it a name

```ini
web1 ansible_host=203.0.113.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

- `web1` is now the host’s name, used in commands and output.
- `ansible_host` holds the real address to connect to.

```bash
ansible web1 -i hosts -m ping
```

**What still hurts:** you now have `web1`, `web2` and `db1`. Running something on all web servers means listing each one.

### Step 4: make a group

```ini
[web]
web1 ansible_host=203.0.113.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/my-key.pem
web2 ansible_host=203.0.113.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/my-key.pem

[db]
db1 ansible_host=203.0.113.20 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

- `[web]` starts a group. Hosts below it belong to it until the next header.

```bash
ansible web -i hosts -m ping
```

**What still hurts:** the same user and key are copied on every line. Change the key and you edit every line.

### Step 5: group variables

```ini
[web]
web1 ansible_host=203.0.113.10
web2 ansible_host=203.0.113.11

[db]
db1 ansible_host=203.0.113.20

[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

- `[web:vars]` sets values for every host in `web`.

**What still hurts:** `db1` needs the same values, and a second `[db:vars]` block would be a copy.

### Step 6: a group of groups

Replace the `[web:vars]` block with:

```ini
[prod:children]
web
db

[prod:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

- `[prod:children]` says the group `prod` contains the groups `web` and `db`.
- `[prod:vars]` applies to all of them.

The pattern to remember: a value for one host goes on its line, a value for many goes on their group.

**What still hurts:** you type `-i hosts` every time.

### Step 7: ansible.cfg

Create `ansible.cfg` in the same folder:

```ini
[defaults]
inventory = ./hosts
```

- `[defaults]` is the main settings section.
- `inventory` is the file to use when you give no `-i`.

**Why the command gets shorter.** Before, you typed `ansible web -i hosts -m ping`. Ansible now reads the inventory path from the config, so `ansible web -m ping` is enough.

Other repeated settings can live there too:

```ini
[defaults]
inventory = ./hosts
remote_user = ubuntu
private_key_file = ~/.ssh/my-key.pem
forks = 10
```

- `remote_user` is the username for SSH login.
- `private_key_file` is the key used to log in.
- `forks` is how many servers Ansible works on at the same time. The default is 5.

**Which config file wins?** You can have several on one machine. Ansible checks these places in order and stops at the first one it finds.

| Order | Place | Meaning |
| --- | --- | --- |
| 1 | `ANSIBLE_CONFIG` | A variable holding the path of a config file you choose |
| 2 | `./ansible.cfg` | In the folder you are in now (`./` means “here”) |
| 3 | `~/.ansible.cfg` | In your home folder (`~`). The leading dot makes it hidden |
| 4 | `/etc/ansible/ansible.cfg` | For the whole machine |

The files are not combined. If number 2 is used, settings written only in number 3 are ignored.

**A folder anyone can write to.** Another user could put their own `ansible.cfg` there and change what your Ansible does. So Ansible ignores that file and shows a warning.

```bash
ls -ld .
chmod o-w .
```

- `ls -ld .` shows the permissions of the current folder.
- `chmod o-w .` removes write permission from other users.

**Check it yourself.** Run `ansible --version` in your project folder and find the `config file =` line. Run `cd /tmp`, then `ansible --version` again, and compare.

### Step 8: the same inventory in YAML

**The situation.** The INI file works. Then you join a team whose inventory looks like a playbook.

**The problem.** With many nested groups and variables, the INI headers (`:vars`, `:children`) make it hard to see what is inside what.

**Solution:** write the inventory in YAML, where indentation shows the nesting. (YAML is taught fully in Chapter 4.)

```yaml
# hosts.yml
all:
  children:
    prod:
      vars:
        ansible_user: ubuntu
      children:
        web:
          hosts:
            web1:
              ansible_host: 203.0.113.10
        db:
          hosts:
            db1:
              ansible_host: 203.0.113.20
```

- `all` is the top group.
- `children` lists the groups inside a group.
- `hosts` lists the servers in a group. Each name ends with a colon.
- `vars` holds that group’s variables.

```bash
ansible-inventory -i hosts.yml --graph
```

Both formats mean the same. Use INI for small labs and YAML when the structure gets deep.

## Chapter 2: SSH trust

Ansible has no agent. It reaches every Linux server through **SSH**, so if SSH fails, Ansible fails.

### Quick refresher: what is SSH?

**SSH** (Secure Shell) lets you run commands on another machine over an encrypted connection.

| Part | Where | Job |
| --- | --- | --- |
| SSH client (`ssh`) | Your control node | Starts the connection |
| SSH server (`sshd`) | The managed node | Listens, usually on port 22 |

```bash
ssh ubuntu@203.0.113.10
```

- `ssh` is the client program.
- `ubuntu` is the user on the server.
- `@` means “at”.
- `203.0.113.10` is the server’s address.

### Problem: passwords

The server has to know it is really you. A password is the simplest way, but it is weak:

- Bots try thousands of passwords against port 22.
- People choose guessable ones and reuse them.
- The password is sent to the server (inside the encrypted connection), so a fake or hacked server can capture it.
- Automation would have to type it or store it somewhere.

### Solution: key-based access

You make a **pair** of files that belong together.

| Key | Like | Where it lives |
| --- | --- | --- |
| Private key | Your key | Only on your machine. Never share it |
| Public key (`.pub`) | A lock | On the server, in `~/.ssh/authorized_keys` |

At login the server asks your machine to prove it holds the private key. Your machine signs a piece of data, and the server checks the signature with the public key. The private key never travels.

### Generate a key pair

Run this on the control node:

```bash
ssh-keygen -t ed25519 -C "ansible-control" -f ~/.ssh/ansible_key
```

| Part | Meaning |
| --- | --- |
| `ssh-keygen` | The program that creates SSH keys |
| `-t` | **Type** of key, meaning which algorithm |
| `ed25519` | A modern elliptic-curve signature algorithm: short keys, fast and strong |
| `-C "ansible-control"` | A comment, a label so you recognise the key later |
| `-f ~/.ssh/ansible_key` | **File** name to save it as |

The older choice is `-t rsa -b 4096`, where `-b` is the key size in bits. Use it for old systems that do not support ed25519.

It then asks for a **passphrase**, which encrypts the private key file. If someone steals the file, they still need the passphrase. For unattended automation people sometimes leave it empty, so protect that file carefully.

You now have `ansible_key` (private) and `ansible_key.pub` (public).

### Put the public key on the server

```bash
ssh-copy-id -i ~/.ssh/ansible_key.pub ubuntu@203.0.113.10
```

- `ssh-copy-id` adds a public key to the server’s `authorized_keys`.
- `-i` chooses which key to copy.
- It needs a way in first, usually the password, one last time.

```bash
ssh -i ~/.ssh/ansible_key ubuntu@203.0.113.10
```

Here `-i` (identity file) means the **private** key to log in with.

### On AWS: why you skip these two steps

When you create a **key pair** in EC2, AWS generates both keys for you. You download the private key once as a `.pem` file, and AWS keeps only the public key. When you launch an instance with that key pair, the public key is placed in the default user’s `authorized_keys`.

So there is no `ssh-keygen` and no `ssh-copy-id`. You only protect the file and use it:

```bash
mv ~/Downloads/my-key.pem ~/.ssh/
chmod 400 ~/.ssh/my-key.pem
ssh -i ~/.ssh/my-key.pem ubuntu@203.0.113.10
```

- `mv` moves the file into your SSH folder.
- `chmod 400` lets only you read it. SSH refuses a private key that others can read.
- The user is `ubuntu` on Ubuntu and `ec2-user` on Amazon Linux.

AWS cannot give you the `.pem` again, so do not lose it. You still use `ssh-keygen` for servers outside AWS, or to give another person or Jenkins their own key.

### How Ansible uses all this

```ini
[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

These two lines do the job of `ssh -i <key> <user>@<address>`.

If your key has a passphrase, load it once so Ansible is not stopped by the question:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/ansible_key
```

- `ssh-agent` holds unlocked keys in memory. `-s` prints shell commands, and `eval` runs them.
- `ssh-add` unlocks a key and gives it to the agent.

### Problem: “Are you sure you want to continue connecting?”

Keys also work in the other direction. Your **user key** proves who you are. The server’s **host key** proves which server you reached. On the first connection SSH asks you to confirm it, and automation cannot answer.

```bash
ssh-keyscan -H 203.0.113.10 >> ~/.ssh/known_hosts
```

- `ssh-keyscan` fetches the server’s host key.
- `-H` stores the address in scrambled (hashed) form.
- `>>` adds to the end of the file.
- `known_hosts` is your list of servers already trusted.

It trusts whatever answers, so compare the fingerprint through a trusted channel when it matters. For throwaway lab servers only, you can put `host_key_checking = False` under `[defaults]` in `ansible.cfg`. This removes protection against an impostor server.

### When login fails

```bash
ssh -v -i ~/.ssh/my-key.pem ubuntu@203.0.113.10
```

`-v` (verbose) shows each step, so you can see which key was offered. Then check the username, the key file, its permissions, and that the firewall allows port 22.

## Chapter 3: Ad-hoc commands

You can reach the servers. Now make them do something with one-off **ad-hoc** commands.

**Ad hoc** is Latin for “for this”: a command made for one immediate purpose and not saved in a file.

### The syntax

```bash
ansible <hosts> -i <inventory> -m <module> -a "<arguments>" <options>
```

Read it as: **who**, from **which list**, does **what**, with **which details**.

```bash
ansible web -i hosts -m apt -a "name=nginx state=present" --become
```

| Part | In the example | Meaning |
| --- | --- | --- |
| `ansible` | `ansible` | The program for ad-hoc commands |
| `<hosts>` | `web` | **Who**: a host name, a group or `all` |
| `-i` | `-i hosts` | **Inventory**: the file listing your servers |
| `-m` | `-m apt` | **Module**: the tool that does the job |
| `-a` | `-a "name=nginx state=present"` | **Arguments** given to the module |
| options | `--become` | Extra behaviour, here “use sudo” |

You can leave out `-i` when `ansible.cfg` sets the inventory. Other useful options: `-u` (login user), `--private-key` (key file), `-K` (ask for the sudo password), `--check` (dry run) and `-v` (more detail). `ansible-doc apt` lists a module’s arguments.

### Writing one, piece by piece

```bash
ansible web -a "uptime"
```

- `-a` passes arguments to the module. With no `-m`, the `command` module is used.

### Why pipes fail without a shell

Suppose you want to see only the nginx processes. On Linux you would type:

```bash
ps aux | grep nginx
```

- `ps aux` lists all running processes.
- `|` (pipe) sends that list to the next command.
- `grep nginx` keeps only the lines containing “nginx”.

The **shell** (such as `bash` or `sh`) is what understands `|`. It starts both programs and connects them.

**Problem:** the default `command` module does not use a shell.

```bash
ansible web -a "ps aux | grep nginx"
```

The server runs `ps` and hands it `aux`, `|`, `grep` and `nginx` as plain words. `ps` does not understand them, so it fails.

**Solution:** the `shell` module passes the whole line to a shell on the server.

```bash
ansible web -m shell -a "ps aux | grep nginx"
```

The pipe now works. You may also see the `grep nginx` process itself in the output, which is normal.

| Symbol | What it does in a shell |
| --- | --- |
| `\|` | Passes output to another command |
| `>` and `>>` | Writes or appends output to a file |
| `&&` | Runs the next command only if the first succeeded |

**Rule:** use `command` for a plain command, because it is safer. Use `shell` only when you need these features.

Now install nginx:

```bash
ansible web -m apt -a "name=nginx state=present update_cache=true"
```

- `-m apt` picks the package module.
- `name=nginx` is the package.
- `state=present` means it should be installed.
- `update_cache=true` refreshes the package list first.

**What goes wrong:** permission denied, because installing needs root. **Solution:** add `--become`, which uses sudo.

```bash
ansible web -m apt -a "name=nginx state=present update_cache=true" --become
```

Run it twice. The first run says `CHANGED`, the second `SUCCESS` with no change. That is idempotency.

**What still hurts:** the command lives only in your terminal history. A full server setup is fifteen such commands, in the right order.

## Chapter 4: The playbook masterclass, from an empty file

**The problem.** Ad-hoc commands are not saved, ordered or reviewable. **Solution:** write them in a file called a **playbook**, keep it in Git, and run it any time.

### YAML class: the foundation

YAML is not a programming language. It is a way to write **data** as text. Ansible reads that data and decides what to do. So the first question for any line is: what shape of data is this?

**Before you start.** Indentation means the spaces at the beginning of a line. It is how YAML knows what belongs to what. A **parent** is a line that opens something, and its **children** are the lines indented under it.

- Use **spaces, never Tab characters**.
- Each level down adds **2 spaces**. YAML accepts other counts, but stick to 2.
- Lines at the same level must start in exactly the same column.

Beside each line, the number of spaces before it is written in colour. Each `·` stands for one space. Do not type the dot.

#### 1. Key and value

```yaml
name: nginx
```

`name: nginx` **← 0 spaces** before the key, 1 space after the colon

- **Before the key:** 0 spaces here, because it has no parent.
- **Before the colon:** no space.
- **After the colon:** 1 space, then the value. `name:nginx` would be read as one piece of text.

#### 2. Dictionary (mapping)

A **dictionary** describes one thing using several key-value pairs. Order does not matter.

```yaml
server:
  name: web1
  port: 80
```

`server:` **← 0 spaces** (parent)\
`··name: web1` **← 2 spaces** (child)\
`··port: 80` **← 2 spaces** (child)

- `server:` has no value on its line, so its value is what comes underneath.
- Both keys need the same 2 spaces. If `port` had 3, you would get a syntax error.

A dictionary inside a dictionary adds 2 more:

`server:` **← 0 spaces**\
`··network:` **← 2 spaces** (child of server)\
`····ip: 203.0.113.10` **← 4 spaces** (child of network)\
`····port: 80` **← 4 spaces** (child of network)\
`··name: web1` **← 2 spaces** (child of server again)

Moving back to the left ends the inner dictionary.

#### 3. List

A **list** holds many things of the same kind, in order. Each item starts with a dash and 1 space.

```yaml
packages:
  - nginx
  - git
```

`packages:` **← 0 spaces** (parent)\
`··- nginx` **← 2 spaces**, dash, 1 space\
`··- git` **← 2 spaces**, dash, 1 space

You may see real code with the dash directly under the `p` of `packages`, with 0 spaces. That is also valid. Pick the indented style and stay with it.

#### 4. A list of dictionaries

This is where most people get confused, and it is the shape of every playbook.

```yaml
users:
  - name: deploy
    shell: /bin/bash
  - name: monitor
    shell: /usr/sbin/nologin
```

`users:` **← 0 spaces** (parent)\
`··- name: deploy` **← 2 spaces**, then dash: new item\
`····shell: /bin/bash` **← 4 spaces**: same item\
`··- name: monitor` **← 2 spaces**, then dash: new item\
`····shell: /usr/sbin/nologin` **← 4 spaces**: same item

The dash and its space take 2 columns. So `name` really starts at column 4, and `shell` must start at column 4 too. A new dash means a new item.

```text
users
├── item 1
│   ├── name: deploy
│   └── shell: /bin/bash
└── item 2
    ├── name: monitor
    └── shell: /usr/sbin/nologin
```

#### 5. Set up your editor

Add this to `~/.vimrc` so the Tab key types 2 spaces in YAML files:

```text
autocmd FileType yaml setlocal ts=2 sts=2 sw=2 expandtab
```

#### 6. Value types and quotes

| You write | YAML reads | Note |
| --- | --- | --- |
| `nginx` | text | Quotes not needed |
| `80` | number |  |
| `true`, `yes`, `on` | true | Prefer `true` |
| `false`, `no`, `off` | false | Prefer `false` |
| `"yes"` | text | Quotes force text |
| `1.10` | number 1.1 | Quote version numbers |
| empty, `null`, `~` | nothing |  |

- **No quotes:** simple words and paths.
- **Double quotes:** text with variables, ` :  `, or escapes such as `\n`.
- **Single quotes:** text taken literally, such as a Windows path or a regular expression.
- **File modes:** always `"0644"`, or the number can be misread.

#### 7. Long text

```yaml
script: |
  echo one
  echo two
message: >
  This is one long
  sentence.
```

- `|` keeps every line break. Use it for scripts and file contents.
- `>` joins lines with spaces. Use it for long sentences or commands.
- `|-` and `>-` also remove the final newline.

**Practice:** write a dictionary for one server, a list of three packages, then a list of two users. Draw the tree for each before you run anything.

**From data to a playbook.** A playbook is made of these same shapes. Next we build one from an empty file, adding a new word only when a problem makes us need it.

### The story we will follow

Your team needs a small website on a Linux server. Today it is one server. Next month it may be five, and the server may have to be rebuilt after a failure. We want one set of files that can create the same website again, on any number of servers.

Make a project folder. It will grow as we go:

```text
ansible-lab/
├── ansible.cfg      settings (Chapter 1)
├── hosts            which servers (Chapter 1)
└── site.yml         what to do on them (starting now)
```

### What a playbook is made of

Think of hiring a worker to set up your servers. You hand over an instruction book.

| Part | In the instruction book | In Ansible |
| --- | --- | --- |
| Playbook | The whole book | A YAML file, such as `site.yml` |
| Play | A chapter: “what to do on the web servers” | A set of servers plus the work for them |
| Task | One step: “make sure nginx is installed” | One job, done by one module |
| Module | The tool used for the step | `apt`, `copy`, `user` and so on |
| Arguments | The settings on the tool | `name: nginx`, `state: present` |

```text
playbook (the file site.yml)
├── play 1: web servers
│   ├── task 1: install nginx
│   │   └── module apt, with its arguments
│   └── task 2: start nginx
│       └── module systemd_service, with its arguments
└── play 2: database servers
    └── task 1: install PostgreSQL
        └── module apt, with its arguments
```

Here is that tree as a file:

```yaml
---
- name: Set up the web servers
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: started

- name: Set up the database servers
  hosts: db
  become: true
  tasks:
    - name: Install PostgreSQL
      ansible.builtin.apt:
        name: postgresql
        state: present
```

**Playbook.** The file itself. It is a list of plays, so it can hold one or many.

**Play.** It connects **who** to **what**. `hosts` says who, and `tasks` says what. A new play begins with a dash at the far left. You need a second play when different servers need different work: here the web servers never get PostgreSQL.

**Task.** One step with one goal, using exactly one module. Two goals, such as installing and starting, means two tasks. Then the output shows which one changed or failed.

**Module.** The program that does the job. It checks the server first and changes only what is needed. You do not write how to install. You pick the module and state the result.

**Arguments.** The details given to the module: which package, and in what state.

**How it runs.**

1. Ansible takes play 1 and finds its servers in the inventory.
2. It runs task 1 on all of those servers.
3. Only then does it move to task 2.
4. When play 1 is finished, it starts play 2.
5. A server that fails a task is left out of the steps after it.

**The difference people mix up:** a play answers “on which servers?”, while a task answers “do what?”. `hosts` belongs to a play. A module belongs to a task.

Other parts, such as variables, handlers, loops and conditions, are added in the versions below, when a problem calls for them.

### Version 1: ask for the software

**The situation.** The server is empty. A website needs a **web server**: a program that waits for a browser’s request and sends back a page. We will use nginx.

**What we need and why.** We want to record “these servers need nginx” in a file. A typed command is forgotten. A file can be read by a teammate, kept in Git and run again after a rebuild.

The file has to answer two questions: on **which servers**, and **what** should be true there.

```yaml
- hosts: web
  tasks:
    - ansible.builtin.apt:
        name: nginx
```

- `hosts: web` answers “which servers”: the `web` group in your inventory.
- `tasks:` answers “what”. It is a list, because real setups need several steps, done top to bottom.
- `ansible.builtin.apt:` is the module, the tool for Ubuntu packages.
- `name: nginx` tells the tool which package.
- The dash before `hosts` starts a **play**: one group of servers plus the work for them.

```bash
ansible-playbook site.yml
```

**What happens.** The task fails with a permission error.

### Version 2: get permission to change the system

**The situation.** You log in as `ubuntu`, an ordinary user. Installing software changes the whole system, and Linux allows that only to root. By hand you would type `sudo`.

**What we need and why.** We must tell Ansible to use sudo. Logging in as root directly would be riskier, because every action would have full power and SSH root login is usually disabled.

```yaml
---
- hosts: web
  become: true
  tasks:
    - ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
```

- `become: true` means “switch to root with sudo” for every task in this play.
- `state: present` says the result we want: installed. We describe the result, so a second run does nothing. `absent` would remove it, and `latest` would upgrade it.
- `update_cache: true` refreshes the package list first. A new server may have an old list and fail to find the package.
- `---` marks the start of the YAML document.

If sudo asks for a password, run with `-K`.

**Check it.** `ansible web -a "nginx -v"` prints the installed version.

**What is still missing.** The output shows only `TASK [ansible.builtin.apt]`. It does not say why the task exists.

### Version 3: say what you intend, and keep it running

**The situation.** Two problems. With ten tasks, unnamed output is unreadable, so when one fails you cannot tell which step it was. Also, installed does not mean running: after a reboot the website could stay down.

**What we need and why.** A sentence on each step saying its intention, and a task that states nginx must be running now and after every reboot.

```yaml
---
- name: Set up the team website
  hosts: web
  become: true
  tasks:
    - name: Install the web server
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Keep the web server running, also after reboot
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true
```

- `- name:` on the play or task is for humans. It appears in the output.
- `name: nginx` under a module is for the module. It is the package or service.
- `systemd_service` controls services, like `systemctl`.
- `state: started` means running now. `enabled: true` means start at boot.
- The order matters: a service cannot start before it is installed.

**Check it.** Run the playbook twice. The first run shows `changed`, the second `ok`. Then run `curl http://203.0.113.10` from your machine. Port 80 must be open in the firewall or security group.

**What is still missing.** You see nginx’s welcome page. The server works, but it shows nothing of yours.

### Version 4: put your own files on the server

**The situation.** A web server only delivers files. Ubuntu’s nginx looks for them in `/var/www/html` on the **server**. Your page was written on **your machine**, so the server has never seen it.

**Which files.** The website’s content: here one page, `index.html`, the file a web server sends when a visitor asks for the site’s front page. Images and stylesheets would be handled the same way.

**Why not copy it by hand with `scp`?** You would repeat it for every server, after every change and after every rebuild. Servers would slowly end up with different versions. In the playbook, the copy in your project is the single original.

Create `index.html` next to `site.yml`:

```html
<h1>Welcome to our team site</h1>
```

Add this task under `tasks:`, after the install:

```yaml
    - name: Publish the home page
      ansible.builtin.copy:
        src: index.html
        dest: /var/www/html/index.html
        mode: "0644"
```

- `copy` sends a file from your machine to the server without altering it.
- `src` is **where it comes from**, on your machine.
- `dest` is **where it must end up**, on the server.
- `mode: "0644"` sets permissions: the owner may read and write, others may only read. nginx runs as another user, so it must be able to read the file.

**What Ansible does.** It compares the two files. If they are the same it reports `ok` and sends nothing. If you edited the page it copies it and reports `changed`.

**Check it.** `curl http://203.0.113.10` now shows your heading.

**What is still missing.** The page is yours, but nginx’s own behaviour, such as which port it uses, is still the default.

### Before Version 5: how nginx works

**What is nginx?** A web server. A browser asks for a page, and nginx finds the file and sends it back.

**It uses two different places on the server:**

| Path | What lives there |
| --- | --- |
| `/etc/nginx/sites-available/default` | **Settings:** which port to wait on, which folder has the pages |
| `/var/www/html/` | **Web pages**, such as `index.html` |

nginx reads the settings, and the `root` line tells it where the pages are:

```nginx
server {
    listen 80;              # the port
    root /var/www/html;     # the folder with the pages
    index index.html;       # the page shown first
}
```

**What does the Ansible task do?**

```yaml
- name: Configure how nginx serves the site
  ansible.builtin.template:
    src: site.conf.j2                          # my file, on my PC
    dest: /etc/nginx/sites-available/default   # the server's settings file
    mode: "0644"                               # owner edits, others only read
  notify: Reload nginx
```

`site.conf.j2` is a config file I write myself. I can name it anything, as long as `src` matches. Its content must be valid nginx settings.

**Ansible does not watch files.** It acts only when I run the playbook:

1. It fills the blanks in my file.
2. It compares the result with the file on the server.
3. **Same:** nothing happens (`ok`).
4. **Different:** it replaces the server's file (`changed`) and notifies the handler.

The handler then reloads nginx, so the new settings take effect. It runs after the other tasks have finished.

### Version 5: one config file, different values

**The situation.** A **configuration file** tells a program how to behave. For nginx it says which port to listen on and which folder holds the pages. Your test server must use port 8080, and another server may need 80.

**Why `copy` is not enough.** `copy` sends a file exactly as it is. You would need one nearly identical file per port, and every other fix would be made in each of them.

**What we need.** One file with a blank in it, and a place to write the value. The file with blanks is a **template**, and the value is a **variable**.

Create `site.conf.j2` next to `site.yml`. The `.j2` ending marks a Jinja2 template:

```nginx
server {
    listen {{ site_port }};
    root /var/www/html;
    index index.html;
}
```

- `listen` is the port nginx waits on.
- `root` is the folder with your pages.
- `index` is the front page file.
- `{{ site_port }}` is the blank.

Add the value to the play, and the task that fills the blank:

```yaml
- name: Set up the team website
  hosts: web
  become: true
  vars:
    site_port: 8080
  tasks:
    # keep the tasks from versions 3 and 4 here
    - name: Configure how nginx serves the site
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/sites-available/default
        mode: "0644"
```

- `vars:` is where the play keeps its values.
- `template` fills the blanks on your machine, then sends the finished file.
- `dest` is the file Ubuntu’s nginx reads for its default site. You replace it, so use a lab server.

**Check it.** `ansible web -a "cat /etc/nginx/sites-available/default"` shows `listen 8080;`.

**What is still missing.** The file says 8080, yet `curl http://203.0.113.10:8080` fails. nginx read its configuration when it started and has not read it again.

#### Going further with templates (Jinja2)

**The problem.** A blank for one value is not enough. You want a page that shows each server’s own name and lists the team, and the list changes over time.

**Solution:** the template language, **Jinja2**, can also decide and repeat.

Create `status.html.j2`:

```text
<h1>Server: {{ inventory_hostname | upper }}</h1>
<ul>
{% for person in team %}
  <li>{{ person }}</li>
{% endfor %}
</ul>
{% if site_port != 80 %}
<p>Test server on port {{ site_port }}</p>
{% endif %}
```

```yaml
  vars:
    site_port: 8080
    team:
      - Rafi
      - Nila
  tasks:
    - name: Publish the status page
      ansible.builtin.template:
        src: status.html.j2
        dest: /var/www/html/status.html
        mode: "0644"
```

| Syntax | Meaning |
| --- | --- |
| `{{ }}` | Put a value here |
| `{% %}` | Do something: loop or decide |
| `{% for %}` ... `{% endfor %}` | Repeat for each item |
| `{% if %}` ... `{% endif %}` | Include only if true |
| `\| upper` | A **filter**, which changes a value |
| `!=` | Is not equal to |

`inventory_hostname` is the server’s name from your inventory. Other useful filters are `default(80)` for a fallback and `join(', ')` to turn a list into text.

### Version 6: apply the change, but only when there is one

**The situation.** A running program does not notice that its config file changed. It has to be told to read it again.

**The obvious idea, and its problem.** Add a task that restarts nginx. It would run every time you run the playbook, even when nothing changed, and a restart drops visitors’ connections.

**What we need.** “**If** the config changed, **then** reload.” A task that runs only when another task tells it something changed is a **handler**.

```yaml
  tasks:
    - name: Configure how nginx serves the site
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/sites-available/default
        mode: "0644"
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: reloaded
```

- `notify:` means “if I changed something, call this handler”. It belongs to the task.
- `handlers:` is a separate list, level with `tasks`.
- The handler’s name must match the `notify` text exactly.
- `state: reloaded` re-reads the config without stopping the service.
- Handlers run once, after all tasks, even if several tasks called them.

If a later task fails, the pending handler does not run. Remember this when a config change seems to be ignored.

**Check it.** Change `site_port` and run: the handler appears in the output. Run again: it does not.

**What is still missing.** A real server needs more than nginx, and several user accounts.

### Version 7: the same job for many items

**The situation.** To get your website’s code and test it, the server needs `git` and `curl`. Your team also needs two accounts: `deploy` to publish the site and `monitor` to watch it. Separate accounts show who did what, and each gets only the access it needs.

**The problem.** One task per item means copied blocks that differ by a single word. A change to one is easily missed in the others.

**What we need.** One task that says “do this **for each** item in a list”: a **loop**.

```yaml
    - name: Create the team accounts
      ansible.builtin.user:
        name: "{{ item }}"
        state: present
      loop:
        - deploy
        - monitor

    - name: Install the tools we need
      ansible.builtin.apt:
        name:
          - git
          - curl
        state: present
```

- `loop:` holds the list, and the task runs once per item.
- `item` is the current one: first `deploy`, then `monitor`.
- `user` manages accounts.
- Packages need no loop: `apt` accepts a list and installs them in one go, which is faster.

**Check it.** `ansible web -a "id deploy"` shows the account.

**What is still missing.** These tasks assume every server is Ubuntu.

#### Loops over items with several properties

**The problem.** Each account now needs its own shell. A list of plain names cannot carry that.

**Solution:** make each item a dictionary.

```yaml
    - name: Create the team accounts
      ansible.builtin.user:
        name: "{{ item.name }}"
        shell: "{{ item.shell }}"
      loop:
        - name: deploy
          shell: /bin/bash
        - name: monitor
          shell: /usr/sbin/nologin
      loop_control:
        label: "{{ item.name }}"
```

- `item.name` reads the `name` of the current item.
- `/usr/sbin/nologin` means the account cannot open a shell.
- `loop_control` with `label` keeps the output short by showing only the name.

If your data is one dictionary, such as `ports: {http: 80, https: 443}`, use `loop: "{{ ports | dict2items }}"` and read `item.key` and `item.value`.

### Version 8: different servers, different tools

**The situation.** A second team gives you a Red Hat family server, such as Amazon Linux. It has no `apt`; it uses `dnf`. Your playbook fails there.

**What we need.** Ansible must first know what each server is, then choose. Before running tasks it collects **facts** about every host: operating system, memory, addresses and more. `when` lets a task use them.

```yaml
    - name: Install the web server on Ubuntu
      ansible.builtin.apt:
        name: nginx
      when: ansible_facts['os_family'] == "Debian"

    - name: Install the web server on Red Hat family
      ansible.builtin.dnf:
        name: nginx
      when: ansible_facts['os_family'] == "RedHat"
```

- `ansible_facts['os_family']` is the fact. Ubuntu reports `Debian`.
- `when:` runs the task only if the condition is true, otherwise it shows `skipping`.
- `==` means “is equal to”.
- No `{{ }}` is needed inside `when`.

**Check it.** `ansible web -m setup` prints all facts.

This covers installation only. Red Hat keeps nginx’s config and pages elsewhere, so the earlier copy and template tasks would need other paths.

#### Conditions that combine, and conditions on results

**The problem.** After updates, Ubuntu sometimes needs a reboot. Rebooting every time would interrupt visitors for nothing.

**Solution:** check first, keep the answer, then decide.

```yaml
    - name: Check whether a reboot is needed
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_file

    - name: Reboot only if needed
      ansible.builtin.reboot:
      when:
        - ansible_facts['os_family'] == "Debian"
        - reboot_file.stat.exists
```

- `stat` asks about a file without changing it.
- `register` keeps the answer (you will use it again in Version 9).
- `reboot` restarts the server and waits for it to return.
- A list under `when` means **and**: all must be true.

| Condition | True when |
| --- | --- |
| `a == 1 or b == 2` | Either is true |
| `inventory_hostname in ['web1', 'web2']` | The name is in the list |
| `site_port is defined` | The variable exists |
| `not reboot_file.stat.exists` | The file is absent |

With a `loop`, `when` is checked separately for each item.

### Version 9: look before you act

**The situation.** Deployments fail when a disk is full. You want to see the free space first.

**The problem.** Ansible runs `df` but does not show its output, and it reports `changed` although reading changes nothing.

**What we need.** Keep the result, print it, and tell Ansible the truth about change.

```yaml
    - name: Read free disk space
      ansible.builtin.command: df -h /
      register: disk
      changed_when: false

    - name: Show free disk space
      ansible.builtin.debug:
        var: disk.stdout_lines
```

- `df -h /` reports the main disk in readable units.
- `register: disk` stores the result under the name `disk`.
- `changed_when: false` marks the task as read-only.
- `debug` prints. `stdout_lines` is the output, line by line.

**A related problem: scripts that must run once.** Ansible cannot know what your script does, so it runs it every time. Initialising a database twice can destroy data.

```yaml
    - name: Initialise the database once
      ansible.builtin.command:
        cmd: /opt/app/init-db.sh
        creates: /var/lib/app/.initialised
```

- `cmd` is what to run.
- `creates` names a marker file. If it exists, the task is skipped. Your script has to create it.

The script here is an example and must already exist on the server.

**What is still missing.** Nothing handles a step that fails halfway.

### Version 10: clean up after a failure

**The situation.** Your deploy script creates a **lock file** so two deployments cannot run together. If it crashes, the lock stays and blocks every later deployment.

**The problem.** Ansible stops working on a host at the first failed task, so a cleanup task written afterwards never runs.

**What we need.** Try the work, react if it fails, and clean up in both cases.

```yaml
    - name: Deploy safely
      block:
        - name: Run the deploy script
          ansible.builtin.command: /opt/app/deploy.sh
      rescue:
        - name: Report the failure
          ansible.builtin.fail:
            msg: Deploy failed, check the script output
      always:
        - name: Remove the lock file
          ansible.builtin.file:
            path: /tmp/deploy.lock
            state: absent
```

- `block` is the work you try.
- `rescue` runs only if something in the block fails.
- `fail` stops with your message, so the run is still reported as failed.
- `always` runs in both cases.
- `file` with `state: absent` deletes the file.

**What is still missing.** The playbook is now long, and every run goes through all of it.

### Version 11: run only the part you changed

**The situation.** You edited one line of the nginx config. Running installs, accounts and deployment again wastes time, and on a live server you want to touch as little as possible.

**What we need.** Labels on tasks, so we can ask for one group.

```yaml
    - name: Configure how nginx serves the site
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/sites-available/default
        mode: "0644"
      notify: Reload nginx
      tags: [config]
```

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff --tags config
ansible-playbook site.yml --tags config
```

- `tags: [config]` gives the task the label `config`.
- `--syntax-check` looks for writing mistakes first.
- `--check` rehearses without changing, and `--diff` shows what would differ.
- `--tags config` runs only the labelled tasks.

The same three commands in this order make a safe habit: check the writing, rehearse, then apply.

| Other option | Use it when |
| --- | --- |
| `--limit web1` | You want to try one server first |
| `--start-at-task "name"` | A long run failed near the end |
| `-K` | sudo asks for a password |
| `-vvv` | You need to see why something fails |

### Putting it all together: every level

**Problem:** you have now learned each idea on its own, but in a long file it is easy to lose which line belongs to which. Everything below was introduced in Versions 1 to 11. One small addition: when a loop item is a dictionary, `item.name` reads its `name` key.

```yaml
- name: Full example            # 0: dash of the play
  hosts: web                    # 2: play keys
  become: true
  vars:                         # 2
    app_dir: /opt/app           # 4: dictionary children
    packages:                   # 4
      - git                     # 6: list items
      - curl
  tasks:                        # 2
    - name: Install packages    # 4: dash of a task
      ansible.builtin.apt:      # 6: task keys
        name: "{{ packages }}"  # 8: module arguments
        state: present
      when: ansible_facts['os_family'] == "Debian"  # 6

    - name: Create users
      ansible.builtin.user:
        name: "{{ item.name }}"
        shell: "{{ item.shell }}"
      loop:                     # 6: task key
        - name: deploy          # 8: dash of a loop item
          shell: /bin/bash      # 10: same item

    - name: Grouped tasks
      block:                    # 6
        - name: Make directory  # 8: a task inside the block
          ansible.builtin.file: # 10
            path: "{{ app_dir }}"  # 12
            state: directory
          notify: Say done      # 10

  handlers:                     # 2: same level as tasks
    - name: Say done            # 4
      ansible.builtin.debug:    # 6
        msg: Done               # 8
```

The shape of it:

```text
playbook (a list)
└── play (a dictionary)
    ├── name, hosts, become
    ├── vars (a dictionary)
    ├── tasks (a list)
    │   └── task (a dictionary)
    │       ├── name
    │       ├── module (a dictionary of arguments)
    │       └── when, loop, notify
    └── handlers (a list)
```

| Line | Spaces | Its parent |
| --- | --- | --- |
| `- name:` of a play | 0 | The file |
| `hosts`, `vars`, `tasks`, `handlers` | 2 | The play |
| `- name:` of a task | 4 | `tasks` or `handlers` |
| Module name, `loop`, `when`, `notify` | 6 | The task |
| Module arguments | 8 | The module |

`name` and `state` sit under the module because they are **its arguments**. `when` is level with the module because it is an instruction **about the task**.

**Find the parent of any line:** go upward to the first line that starts further left.

| Mistake | What happens | Fix |
| --- | --- | --- |
| A Tab character | Syntax error | Use spaces |
| `state` level with the module name | Error about an invalid task attribute | Indent it under the module |
| `when` under the module | Error about an unsupported parameter | Move it level with the module name |
| Tasks at different columns | Syntax error | Align the dashes |
| `handlers` indented inside `tasks` | Syntax error | Put it level with `tasks` |

### Variables inside YAML

```yaml
dest: "{{ app_dir }}/config"
when: app_port == 80
```

`{` at the start of a value means “dictionary” to YAML, so a value beginning with `{{` needs quotes. `when` takes no braces because Ansible already treats it as an expression.

### Strange things you will meet in real code

| You see | What it means |
| --- | --- |
| `---` | Start of a YAML document |
| `#` | Comment |
| `[web, db]` | A list on one line |
| `{name: deploy, uid: 1001}` | A dictionary on one line |
| `apt: name=nginx state=present` | Old one-line style. Prefer the indented form |
| `"{{ item.name }}"` | The `name` key of the current loop item |
| `with_items:` | Older form of `loop:` |
| `"{{ port \| default(80) }}"` | A filter: use 80 if `port` is not set |
| `when:` followed by a list | All conditions must be true |
| `ignore_errors: true` | Continue even if the task fails |
| `no_log: true` | Hide the output, for secrets |
| `become_user: postgres` | Run as that user instead of root |
| `delegate_to: localhost` | Run this task on another machine |
| `!vault` | An encrypted value |

### Check your YAML

```bash
ansible-playbook site.yml --syntax-check
```

The error gives a line and column, but the real mistake is often on that line or the one just above. Check tabs, alignment, the space after the colon, and quotes.

### Check for bad habits with ansible-lint

**The problem.** `--syntax-check` passes, yet the playbook may still have unnamed tasks, loose file permissions or `command` where a module exists.

**Solution:** a **linter**, a program that reviews your files against good practice without running them.

```bash
pipx install ansible-lint
ansible-lint site.yml
```

| Message | What to fix |
| --- | --- |
| `name[missing]` | Give the task a name |
| `fqcn` | Use the full module name |
| `no-changed-when` | Tell Ansible when a command changes something |
| `risky-file-permissions` | Set `mode` |

Your safe order is now: syntax check, lint, dry run with `--check`, then the real run.

### YAML traps to remember

| Trap | Wrong | Right |
| --- | --- | --- |
| Value starting with a variable | `path: {{ dir }}/app` | `path: "{{ dir }}/app"` |
| Colon inside text | `msg: Result: ok` | `msg: "Result: ok"` |
| File mode | `mode: 644` | `mode: "0644"` |
| Text that looks boolean | `answer: yes` | `answer: "yes"` |

For long text, `key: |` keeps line breaks and `key: >` joins the lines into one.

## Chapter 5: Variables, when one playbook must serve different servers

In Version 5 you met a variable, `site_port`, written inside the playbook. That was enough for one server. Now the team grows.

### Step 1: different values for different groups

**The situation.** You have test servers and production servers. Test uses port 8080 and production uses 80.

**The problem.** `vars:` inside the play holds one value. You would edit the playbook before each run, and one day forget, putting the test port on production. Or you would keep two copies of the playbook and fix every bug twice.

**What we need.** The playbook should say **what to do**. The values should live **somewhere else**, chosen by which servers are being configured.

**Solution: group\_vars.** A file named after an inventory group is loaded automatically for that group’s servers.

Put the servers in two groups in `hosts`:

```ini
[test]
web1 ansible_host=203.0.113.10

[prod]
web2 ansible_host=203.0.113.11

[web:children]
test
prod

[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

Then create the folder and files:

```text
ansible-lab/
├── hosts
├── site.yml
└── group_vars/
    ├── test.yml
    └── prod.yml
```

```yaml
# group_vars/test.yml
site_port: 8080
```

```yaml
# group_vars/prod.yml
site_port: 80
```

Now **delete** the `vars:` block from `site.yml`. The play’s own value would win over these files.

- The folder name must be exactly `group_vars`.
- The file name must match the group name.
- Inside are plain `key: value` lines, with no dash and no `vars:`.

**Check it.**

```bash
ansible web -m debug -a "var=site_port"
```

`debug` prints the value each server would get: 8080 for `web1`, 80 for `web2`.

### Step 2: one server is special

**The problem.** `web2` already has another program on port 80. Changing `prod.yml` would change every production server.

**Solution: host\_vars**, a file named after one host.

```yaml
# host_vars/web2.yml
site_port: 8000
```

Put `host_vars/` next to `group_vars/`. For a value shared by every server, use `group_vars/all.yml`.

### Step 3: who wins?

**The problem.** The same name now exists in several places. You need to predict the result.

**The rule:** the more specific or the more deliberate the place, the stronger it is.

```text
weakest
│  role defaults          (Chapter 6)
│  group_vars/all
│  group_vars/<group>
│  host_vars/<host>
│  play vars and vars_files
│  task vars
│  register and set_fact
▼  -e on the command line
strongest
```

This is a simplified order. **A one-time change** uses `-e`:

```bash
ansible-playbook site.yml -e "site_port=9090"
```

`-e` means extra variable. It overrides everything and is not saved anywhere.

### Step 4: secrets

**The situation.** The website’s program needs a database password. The server needs it in a settings file.

**The problem.** A password written in `group_vars` goes into Git. Everyone who can read the repository can read it, and Git history keeps it even after you delete the line.

**What we need.** A file that can live in Git but cannot be read without a password.

**Solution: Ansible Vault.**

```bash
ansible-vault create secrets.yml
```

It asks for a vault password and opens an editor. Write:

```yaml
db_password: change-me
```

Save. The file on disk is now encrypted. Create the template `app.env.j2`:

```text
DB_PASSWORD={{ db_password }}
```

Load the secret in the play and write the file:

```yaml
- name: Configure the application secret
  hosts: web
  become: true
  vars_files:
    - secrets.yml
  tasks:
    - name: Write the application settings
      ansible.builtin.template:
        src: app.env.j2
        dest: /etc/myapp.env
        mode: "0600"
      no_log: true
```

- `vars_files:` lists extra variable files for the play.
- `mode: "0600"` lets only the owner, root, read the file on the server.
- `no_log: true` keeps the password out of the screen output.

```bash
ansible-playbook site.yml --ask-vault-pass
```

| Command | Use |
| --- | --- |
| `ansible-vault view secrets.yml` | Read it |
| `ansible-vault edit secrets.yml` | Change it |
| `ansible-vault encrypt file.yml` | Encrypt an existing file |

Once a playbook loads a vault file, every run of it needs the vault password.

**What is still missing.** Values are tidy now, but `site.yml` itself keeps growing.

### Step 5: variables that hold more than one value

**The problem.** A database has a name, a port and several users. Separate variables for each become a mess.

**Solution:** use lists and dictionaries as values.

```yaml
database:
  name: shop
  port: 5432
admins:
  - rafi
  - nila
```

| You write | You get |
| --- | --- |
| `{{ database.port }}` | 5432 |
| `{{ database['name'] }}` | shop |
| `{{ admins[0] }}` | rafi, because counting starts at 0 |

The types are text, number, boolean, list and dictionary.

### Step 6: where can a variable be seen?

**The problem.** A variable works in one play and is “undefined” in the next.

**The reason** is **scope**, the area where a variable is visible.

| Scope | Set by | Visible to |
| --- | --- | --- |
| Global | `-e`, configuration, environment | Everything in the run |
| Play | `vars`, `vars_files` | That play only |
| Host | Inventory, `group_vars`, facts, `register`, `set_fact` | That server, in later plays of the same run too |

So if two plays need a value, put it in `group_vars`, not in one play’s `vars`.

### Step 7: magic variables, asking about other servers

**The situation.** The web servers need the database server’s address.

**The problem.** Typing the IP into a variable repeats the inventory, and it goes stale.

**Solution:** **magic variables**, which Ansible fills in itself.

| Variable | Holds |
| --- | --- |
| `inventory_hostname` | The current server’s name |
| `group_names` | Groups this server belongs to |
| `groups` | Every group and its servers |
| `hostvars` | The variables of any server |

```yaml
    - name: Show the database address
      ansible.builtin.debug:
        msg: "Database is at {{ hostvars[groups['db'][0]]['ansible_host'] }}"
```

Read it from the inside: `groups['db']` is the list of database servers, `[0]` takes the first, and `hostvars[...]['ansible_host']` reads its address.

## Chapter 6: Roles, when the playbook becomes too big

**The situation.** `site.yml` installs nginx, publishes pages, writes config, creates users and handles secrets. A second project also needs nginx.

**The problem.** Finding one task means scrolling through hundreds of lines. Reusing nginx means copy and paste, and then a fix in one copy is missing from the other.

**What we need.** To pack everything about one job into one unit that any playbook can call by name.

**Solution: a role.** A role is a folder with a fixed layout. Ansible knows what each subfolder is for, so you do not have to list the files.

### Step 1: create the skeleton

```bash
ansible-galaxy role init roles/nginx
```

- `ansible-galaxy role` works with roles.
- `init` creates an empty one.
- `roles/nginx` is where, and `nginx` is its name.

```text
roles/nginx/
├── tasks/main.yml       what to do
├── handlers/main.yml    reactions to changes
├── templates/           files with blanks (.j2)
├── files/               files sent as they are
├── defaults/main.yml    values the user may change
├── vars/main.yml        values the user should not change
└── meta/main.yml        description and dependencies
```

### Step 2: move each piece

Move `index.html` into `files/` and `site.conf.j2` into `templates/`.

```yaml
# roles/nginx/defaults/main.yml
site_port: 80
```

```yaml
# roles/nginx/tasks/main.yml
- name: Install the web server
  ansible.builtin.apt:
    name: nginx
    update_cache: true

- name: Publish the home page
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
    mode: "0644"

- name: Configure how nginx serves the site
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/sites-available/default
    mode: "0644"
  notify: Reload nginx
```

```yaml
# roles/nginx/handlers/main.yml
- name: Reload nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: reloaded
```

Notice what disappeared:

- There is no `tasks:` or `handlers:` line. The folder name already says it.
- There is no `hosts:`. A role says **what**, never **where**.
- `src:` has no path. `copy` looks in `files/`, and `template` looks in `templates/`.
- Indentation starts again at 0, because each file is its own list.

### Step 3: call the role

```yaml
- name: Set up the team website
  hosts: web
  become: true
  roles:
    - nginx
```

`roles:` lists the roles to apply, in order. Ansible looks for them in the `roles/` folder next to the playbook.

**Check it.** Run `ansible-playbook site.yml`. The output now shows `nginx : Install the web server`, with the role name first.

**defaults or vars?** Put a value in `defaults/` when the caller should be able to change it, such as the port. `group_vars` beats it. Put it in `vars/` when it is part of how the role works; `group_vars` cannot override that.

**What is still missing.** Ansible’s built-in modules cannot manage everything.

## Chapter 7: Collections, when the built-in tools are not enough

**The situation.** Your website listens on port 8080, but the server runs a firewall (`ufw`) that must allow that port.

**The problem.** The modules you have used so far start with `ansible.builtin`. None of them manages `ufw`. You could use `command: ufw allow 8080`, but then you have to judge yourself whether anything changed.

**What we need.** A module made for this tool.

**Solution: collections.** A collection is a package of modules, plugins and roles, published separately from the Ansible engine. `ansible-core` is the engine, and collections are the extra toolboxes.

### Step 1: read a module’s full name

```text
community.general.ufw
│         │       └── module: the tool
│         └────────── collection: the toolbox
└──────────────────── namespace: who publishes it
```

### Step 2: see what you have, then install

```bash
ansible-galaxy collection list
ansible-galaxy collection install community.general
ansible-doc community.general.ufw
```

- `list` shows installed collections. The `ansible` package already includes many, so you may have it.
- `install` downloads one from **Ansible Galaxy**, the public library.
- `ansible-doc` shows the module’s arguments and examples.

### Step 3: use it

```yaml
    - name: Allow visitors to reach the website
      community.general.ufw:
        rule: allow
        port: "{{ site_port }}"
        proto: tcp
```

- `rule: allow` permits the traffic.
- `port` is the same variable nginx uses, so the two cannot drift apart.
- `proto: tcp` is the protocol web traffic uses here.

This adds a rule. It does not switch the firewall on. Before you ever enable a firewall, make sure port 22 is allowed, or you lock yourself out.

**Check it.** `ansible web -a "ufw show added" --become` lists the rules.

### Step 4: make it repeatable for the team

**The problem.** It works on your laptop. A teammate, or Jenkins, has a different set of collections, and the playbook fails there.

**Solution:** write the needs down in `requirements.yml`.

```yaml
collections:
  - name: community.general
    version: ">=8.0.0"
  - name: amazon.aws
```

```bash
ansible-galaxy collection install -r requirements.yml
```

- `collections:` is the list of what the project needs.
- `version:` sets which versions are acceptable.
- `-r` reads the file and installs everything in it.

**What is still missing.** The `hosts` file is still written by hand.

### Finding modules, and what plugins are

**The problem.** You know what you want to do but not which module does it.

```bash
ansible-doc -l
ansible-doc -l | grep -i user
ansible-doc ansible.builtin.user
```

- `-l` lists available modules.
- `grep -i` filters the list, ignoring capital letters.
- The last command shows one module’s arguments, with examples near the end.

**Plugins.** A module does work on the **managed node**. A **plugin** extends Ansible itself and mostly runs on your control node.

| Plugin type | Job | You have met it as |
| --- | --- | --- |
| Inventory | Fetch the list of servers | `aws_ec2` in Chapter 8 |
| Filter | Change a value | `upper`, `default` |
| Lookup | Read data from outside | `lookup('env', 'HOME')` |
| Connection | Reach a server | SSH |
| Callback | Shape the output | The text you see during a run |

`ansible-doc -t lookup -l` lists the plugins of one type, here lookups.

## Chapter 8: Dynamic inventory, when servers keep changing

**The situation.** Your website now runs on AWS. Servers are added when traffic grows and removed when it falls.

**The problem.** A new EC2 instance gets a new IP address, and a stopped and started one usually does too. Your `hosts` file goes out of date. Ansible then misses new servers or tries to reach dead ones.

**What we need.** To ask AWS, at the moment of running, which servers exist.

**Solution: dynamic inventory.** Instead of a list you wrote, you give Ansible a small file that says how to fetch the list.

### Step 1: give Ansible the means to talk to AWS

```bash
pipx inject ansible boto3 botocore
ansible-galaxy collection install amazon.aws
aws configure
```

- `pipx inject` adds Python libraries into Ansible’s isolated environment.
- `boto3` and `botocore` are the libraries that call AWS.
- `amazon.aws` is the collection with the inventory plugin.
- `aws configure` stores your access key and region. It needs the AWS CLI. The account needs permission to list EC2 instances.

### Step 2: the smallest version

The file name must end in `aws_ec2.yml`. Create `inventory_aws_ec2.yml`:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
```

- `plugin` says who fetches the list.
- `regions` says where to look. Use your own.

```bash
ansible-inventory -i inventory_aws_ec2.yml --graph
```

- `ansible-inventory` shows what Ansible sees.
- `--graph` draws the groups and hosts as a tree.

**What is still wrong.** Stopped servers may appear, and nothing tells web servers from database servers.

### Step 3: filter and group by tags

In AWS, give each server a tag with key `Role` and value `web` or `db`. Then:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
filters:
  instance-state-name: running
keyed_groups:
  - key: tags.Role
    prefix: ""
    separator: ""
compose:
  ansible_host: public_ip_address
```

- `filters` keeps only running instances.
- `keyed_groups` creates groups from a property of each server.
- `key: tags.Role` uses the value of the `Role` tag.
- The empty `prefix` and `separator` make the group name just `web` or `db`.
- `compose` sets the address to connect to. Use `private_ip_address` if Ansible runs inside the same network.

Because the group is still called `web`, your playbook and `group_vars/web.yml` keep working.

### Step 4: log in settings

**The problem.** The `hosts` file held the username and key, and you are no longer using it.

```yaml
# group_vars/all.yml
ansible_user: ubuntu
ansible_ssh_private_key_file: ~/.ssh/my-key.pem
```

And point `ansible.cfg` at the new inventory:

```ini
[defaults]
inventory = ./inventory_aws_ec2.yml
```

**Check it.**

```bash
ansible-inventory --graph
ansible web -m ping
ansible-playbook site.yml
```

Launch another server with the tag `Role=web` and run the graph again. It appears without you editing anything.

## Your turn: rebuild it from zero

Close this page. For each step, say the **problem** first, then write the solution.

| Problem | What you should build |
| --- | --- |
| Ansible does not know the servers | Inventory with names, groups and group variables |
| I need a quick check | An ad-hoc command |
| I must repeat the setup | A playbook, versions 1 to 4 |
| Config changes are ignored | A template and a handler |
| Test and production differ | `group_vars` |
| A password is in Git | Vault |
| The playbook is too long | A role |
| No module for my tool | A collection |
| IP addresses keep changing | Dynamic inventory |

Run each playbook twice. The second run should show `changed=0`.
