
# Creating a Bare Git Repository on a Local or Remote Server

When using Git for collaboration, the central repository is almost always a **bare repository**.
A bare repository contains only the Git database (objects, refs, config, etc.) and has **no working directory**. You never edit files or make commits directly inside it. Developers work in ordinary (non-bare) clones and push/pull to the bare repository.

This is the standard approach described in the [Pro Git book](https://git-scm.com/book/en/v2/Git-on-the-Server-Getting-Git-on-a-Server) and is what hosting services such as GitHub also use under the hood.

**Useful references**
- Pro Git – [Git on the Server: The Protocols](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols)
- Pro Git – [Getting Git on a Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Getting-Git-on-a-Server)
- Video: [Tsoding – Git Bare Repository](https://www.youtube.com/watch?v=iuIdBfjL62s)

---

## Why Bare Repositories?

| Feature           | Normal repository          | Bare repository             |
|-------------------|----------------------------|-----------------------------|
| Working directory | Yes                        | No                          |
| Direct commits    | Yes                        | No (only via push)          |
| Safe to push into | Risky (can overwrite work) | Yes                         |
| Typical use       | Local development          | Central / shared repository |

Convention: bare repositories are named with a `.git` suffix (e.g. `myproject.git`).

---

## 1. Create an Empty Bare Repository on the Server

SSH into the server and create the repository:

```bash
# On the server
mkdir -p ~/git-repos          # or /srv/git, /opt/git, etc.
cd ~/git-repos

# Create the bare repository (recommended name ends with .git)
git init --bare --shared myproject.git
```

- `--bare` : no working tree
- `--shared` : sets group-writable permissions (useful when several users share the same Unix group)

You can also do it in one step:

```bash
git init --bare --shared ~/git-repos/myproject.git
```

**What was created**

```
myproject.git/
├── HEAD
├── config
├── description
├── hooks/
├── info/
├── objects/
└── refs/
```

There is **no** working copy of your source files.

---

## 2. Create a Bare Repository from an Existing Local Repository

### Option A – Clone as bare, then copy to the server

```bash
# On your local machine
cd /path/to/your/project
git clone --bare . ~/tmp/myproject.git

# Copy it to the server
scp -r ~/tmp/myproject.git user@server:~/git-repos/
```

### Option B – Create the bare repo on the server and push

```bash
# On the server
git init --bare --shared ~/git-repos/myproject.git

# On your local machine
git remote add origin user@server:~/git-repos/myproject.git
git push -u origin --all
git push -u origin --tags
```

---

## 3. Clone the Bare Repository (Client Machines)

### Using the short SSH syntax (most common)

```bash
git clone user@server:~/git-repos/myproject.git
```

### Using the explicit `ssh://` URL (useful for custom ports)

```bash
git clone ssh://user@server:2222/home/user/git-repos/myproject.git
```

### Using an SSH config alias (recommended)

In `~/.ssh/config`:

```sshconfig
Host mygit
    HostName server.example.com
    User gituser
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Then simply:

```bash
git clone mygit:~/git-repos/myproject.git
```

---

## 4. Permissions & Multi-User Access

### Shared group (recommended for a small team)

```bash
# On the server
sudo groupadd gitusers
sudo usermod -aG gitusers user1
sudo usermod -aG gitusers user2

# Make the repository group-writable
sudo chgrp -R gitusers ~/git-repos/myproject.git
sudo chmod -R g+rwX ~/git-repos/myproject.git
# or simply re-run:
git init --bare --shared ~/git-repos/myproject.git
```

### Dedicated `git` user + SSH keys (more secure)

```bash
sudo adduser --system --shell /usr/bin/git-shell --home /srv/git git
sudo mkdir -p /srv/git/myproject.git
sudo git init --bare --shared /srv/git/myproject.git
sudo chown -R git:git /srv/git
```

Add developers’ public keys to `/srv/git/.ssh/authorized_keys`.

---

## 5. Typical Daily Workflow

```bash
# First time
git clone mygit:~/git-repos/myproject.git
cd myproject

# Everyday
git pull
# ... edit files ...
git add .
git commit -m "Describe the change"
git push
```

---

## 6. Emacs TRAMP (remote file access)

Open a remote file directly over SSH:

```
C-x C-f /ssh:user@server#2222:~/git-repos/myproject.git/
```

Or with an SSH config alias:

```
C-x C-f /ssh:mygit:~/git-repos/myproject.git/
```

---

## Best Practices

- Always end bare repository names with `.git`
- Store them in a dedicated directory (`~/git-repos`, `/srv/git`, `/opt/git`,...)
- Prefer SSH key authentication over passwords
- Use `--shared` or Unix groups when several people push to the same repository
- Back up the bare repositories regularly (they contain the entire history)
- Consider Git hooks (`post-receive`, `pre-receive`, …) for deployment, CI, or policy enforcement
- For larger teams or when you need a web UI, issues, pull requests, etc., consider Gitea, Forgejo, or GitLab instead of raw bare repositories

---

## Quick Reference

| Goal                           | Command                                                   |
|--------------------------------|-----------------------------------------------------------|
| Create empty bare repo         | `git init --bare --shared myproject.git`                  |
| Create bare from existing repo | `git clone --bare /path/to/repo myproject.git`            |
| Clone over SSH                 | `git clone user@host:path/to/myproject.git`               |
| Clone with custom port         | `git clone ssh://user@host:2222/path/to/myproject.git`    |
| Add remote and push everything | `git remote add origin <url> && git push -u origin --all` |

This setup gives you a simple, secure, and fully functional central Git repository that works with any Git client.
