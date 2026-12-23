# Day 1 Detailed Notes — WSL, Ubuntu, Git and GitHub

**Date:** 23 December 2026  
**Goal:** Land a DevOps role in 3–6 months  
**What was completed:** Ubuntu running on Windows through WSL2, a `~/devops` workspace created, Git configured, SSH authentication set up with GitHub, and the first repository (`Devops-Journey`) published with a README.

These notes explain everything from Day 1 in detail, including the errors that appeared and how they were fixed. Read them slowly. By the end, you should understand not only *which* commands were run, but *why* each one was needed.

---

## 1. The big picture

DevOps work mostly happens on **Linux** systems: cloud servers, containers, and the machines that run websites and applications. Your laptop runs **Windows**. So the first problem to solve was: how do you practise real Linux on a Windows laptop?

The answer is **WSL**.

By the end of Day 1, this chain was working:

```text
Windows laptop
  └─ WSL2 (lets Linux run inside Windows)
       └─ Ubuntu 24.04 (the Linux system you learn in)
            └─ ~/devops (your workspace)
                 └─ projects/Devops-Journey (your Git repository)
                      └─ pushed over SSH to GitHub (public proof of learning)
```

Every later topic — Docker, Kubernetes, Terraform, CI/CD — will build on this foundation.

---

## 2. What WSL means

**WSL = Windows Subsystem for Linux.**

WSL is a feature built into Windows that lets you run a real Linux system inside Windows:

- Windows stays installed and untouched.
- There is no dual-booting (no choosing an operating system at startup).
- You do not manually set up a traditional virtual machine.
- You open Ubuntu like an app, use Linux commands, and close it when done.

A useful mental model: your laptop is a house, Windows is the house, and WSL builds a Linux room inside it. You can walk into the Linux room to work, then walk back out. The house itself does not change.

### WSL 1 vs WSL 2

| | WSL 1 | WSL 2 |
|---|---|---|
| How it works | Translated Linux commands into Windows commands | Runs a real Linux kernel in a lightweight virtual machine managed by Windows |
| Compatibility | Incomplete; some Linux software failed | Much better; Docker and most tools work properly |
| Speed | Slower for many tasks | Faster, especially for Linux files |

Your machine uses **WSL 2**, which is what we want.

### What is a distro?

**Linux** by itself is only the core of an operating system, called the **kernel**. A **distribution** (shortened to **distro**) is a complete Linux system built around that kernel, with its own tools, package manager and default software.

Examples of distros: Ubuntu, Debian, Fedora, Arch Linux.

We chose **Ubuntu** because:
- It is the most common distro in tutorials and job descriptions.
- Most DevOps examples assume Ubuntu or a similar Debian-based system.
- Its package manager, `apt`, is simple to learn.

Each distro installed in WSL is **separate**: it has its own files, its own user account, and its own installed packages. Installing something in one Ubuntu does not install it in another.

### The distros already on your machine

When you ran:

```powershell
wsl --list --verbose
```

the output showed four distros, all on VERSION 2:

- **Ubuntu-20.04** — an older Ubuntu release. It had a `*` next to it, meaning it was the **default** distro (the one that opens when you type `wsl`).
- **Ubuntu-24.04** — a newer Ubuntu release. This is the one chosen for learning.
- **Ubuntu** — another Ubuntu install.
- **docker-desktop** — a special distro that Docker Desktop creates and manages for itself. It is not meant for you to log into. Leave it alone.

The **STATE** column said **Stopped** for all of them. That is normal and healthy: it simply means that Linux system is not running right now. It starts within a second or two when opened, and stops again when you finish, so it does not waste resources in the background.

---

## 3. The first error: `ERROR_ALREADY_EXISTS`

You ran this in PowerShell:

```powershell
wsl --install
```

and got:

```text
Cannot create a file when that file already exists.
Error code: Wsl/InstallDistro/ERROR_ALREADY_EXISTS
```

### What it meant

`wsl --install` tries to enable WSL and install Ubuntu. On your machine, **WSL and Ubuntu were already installed**, so the installer tried to create something that already existed and stopped.

This was not damage and not a failure of your machine. It was actually good news: the setup we planned to do was already done.

### Lesson

In DevOps, an error message is information, not a verdict. Read it fully before reacting. The important part was the error code, `ERROR_ALREADY_EXISTS`, which told us exactly what happened.

### Useful WSL commands (run in PowerShell, on Windows)

```powershell
wsl --list --verbose          # list installed distros, their state and WSL version
wsl --set-default Ubuntu-24.04  # choose which distro opens when you type: wsl
wsl -d Ubuntu-24.04           # start a specific distro
wsl --status                  # show WSL status and default distro
```

Notes:
- `wsl --set-default` only changes which distro opens by default. It does not delete or modify the others, and it is reversible.
- Commands starting with `wsl` are **Windows/PowerShell commands** that manage your Linux systems. They are not Linux commands.

---

## 4. PowerShell vs the Ubuntu terminal

This is one of the most confusing points for beginners, so it is worth stating clearly:

- **PowerShell** is Windows. There, you run Windows commands such as `wsl --list --verbose`.
- **Ubuntu terminal** is Linux. There, you run Linux commands such as `ls`, `cd`, `mkdir`, `git`, `sudo apt update`.

Linux commands mostly do not work in PowerShell, and PowerShell commands do not work in Ubuntu. When a command says “command not found”, one possible reason is that you are typing it in the wrong place.

### How to tell where you are

In Ubuntu, the prompt looks like this:

```text
username@computer-name:~/devops$
```

- `username` — your Linux username
- `computer-name` — your laptop’s name
- `~/devops` — the folder you are currently in (`~` means your Linux home folder)
- `$` — you are a normal user (not the administrator/root user)

---

## 5. Updating Ubuntu with `apt`

Inside Ubuntu, you ran:

```bash
sudo apt update && sudo apt upgrade -y
```

Breakdown:

- `sudo` — “superuser do”: run this command with administrator rights inside Ubuntu. It may ask for your Linux password. Nothing appears on screen while you type the password; that is normal security behaviour.
- `apt` — Ubuntu’s package manager. A **package** is a piece of software Ubuntu knows how to install, update and remove.
- `apt update` — refreshes Ubuntu’s list of available packages and their latest versions. It does not install anything by itself.
- `&&` — means “if the first command succeeds, then run the second”.
- `apt upgrade -y` — installs the newer versions of packages already installed. `-y` means “answer yes automatically” to confirmation questions.

The long output with lines like `Setting up ...` and `Processing triggers for ...` is normal. It means packages were being configured. The sign that everything finished is that the **prompt came back** and waited for your next command.

### Does this modify your system?

- `apt update` only refreshes package lists inside Ubuntu.
- `apt upgrade` **does modify that Ubuntu environment** by installing updated packages inside it.
- Neither command modifies Windows or your other distros.

---

## 6. The Linux filesystem and your workspace

### Important folders

- `~` — your Linux home folder, for example `/home/your-username`. Your personal files and projects belong here.
- `/` — the root of the Linux filesystem; everything starts here.
- `/etc` — system configuration files.
- `/var` — variable data such as logs.
- `/usr` — installed programs and libraries.
- `/tmp` — temporary files.
- `/mnt/c/...` — your Windows C: drive, seen from inside Ubuntu.

### Why work in `~/devops`, not `/mnt/c/...`

When Ubuntu first opened, the prompt showed `/mnt/c/WINDOWS/system32`, because Ubuntu started in the folder PowerShell was in. That is a Windows folder.

Working on the Windows side from Linux is:
- slower, and
- breaks Linux file permissions, which you will learn in Session 2.

So the rule is: **keep DevOps work inside your Linux home folder**.

### Commands you used

```bash
cd ~                 # change directory: go to your Linux home folder
pwd                  # print working directory: show where you are
whoami               # print your Linux username
lsb_release -a       # show Ubuntu version details
mkdir -p ~/devops/notes ~/devops/scripts ~/devops/projects
ls -la ~/devops      # list the contents of ~/devops, including hidden files
```

Explanations:

- `cd` = change directory. `cd ~` goes home. `cd devops` moves into the `devops` folder. `cd ..` moves up one level.
- `pwd` = print working directory. Use it whenever you are unsure where you are.
- `whoami` prints the username you are logged in as.
- `lsb_release -a` printed your Ubuntu version: **Ubuntu 24.04.5 LTS**, codename **noble**. “LTS” means Long Term Support — a stable release supported for years, which is why companies prefer it.
- `mkdir` = make directory. The `-p` flag means “create parent folders as needed, and do not error if the folder already exists”. That is why one command could create `devops` and the three folders inside it.
- `ls` = list. `-l` means long format (permissions, owner, size, date). `-a` means show all files, including hidden ones whose names start with a dot, such as `.bashrc`.

Your workspace now looks like:

```text
~/devops/
├── notes/      # learning notes
├── scripts/    # Bash/Python automation scripts you will write
└── projects/   # cloned repositories and build projects
```

### A small error that taught a big lesson

You first typed:

```bash
lsb-release -a
```

Ubuntu replied that the command was not found and suggested:

```text
command 'lsb_release' from deb lsb-release
```

The correct spelling uses an underscore: `lsb_release`. Linux is exact about spelling, including hyphens versus underscores. When Ubuntu suggests a correction, read it — it is often exactly right.

### Reading `ls -la` output

Example line:

```text
drwxr-xr-x 2 username username 4096 Dec 23 11:57 notes
```

- `d` — this is a directory (folder). A regular file starts with `-`.
- `rwxr-xr-x` — permissions: who can read (`r`), write (`w`) and execute (`x`). This is Session 2’s topic.
- `2` — number of links to this item.
- `username username` — owner and group.
- `4096` — size in bytes.
- `Dec 23 11:57` — last modified date and time.
- `notes` — the name. Folders often appear in blue.

Hidden files you may have seen in your home folder:
- `.bashrc` — settings that run when your terminal starts.
- `.bash_history` — your command history.
- `.profile` — login settings.
- `.cache` — cached data.
- `.sudo_as_admin_successful` — a marker that you have successfully used `sudo` before.

Do not delete hidden files just because you do not recognise them.

---

## 7. What Git is

**Git** is a version control system. It records snapshots of your project over time, called **commits**, so you can:

- see what changed and when,
- go back to an earlier version,
- work on changes safely in **branches**,
- collaborate with other people without overwriting each other’s work.

Git runs on your own machine. Your project folder with Git history is called a **repository**, or **repo**.

**GitHub** is a website that hosts Git repositories online. Git and GitHub are related but not the same thing:

- **Git** = the tool on your computer that tracks changes.
- **GitHub** = the online home where you publish repositories, so others can see them and you have a backup.

For your career goal, GitHub is your public proof of learning. Recruiters and hiring managers can see real projects there, which matters more than listing tools on a CV.

You checked Git was installed with:

```bash
git --version
```

It printed version **2.43.0**, so no installation was needed. If it had said “command not found”, the fix would have been:

```bash
sudo apt install git -y
```

### Telling Git who you are

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

- `git config` sets Git options.
- `--global` means “for all repositories for this user”, stored in `~/.gitconfig`.
- `user.name` and `user.email` are attached to every commit you make, so people know who made the change.
- `init.defaultBranch main` makes new repositories start with a branch named `main`, which is the modern standard.

**Privacy note:** the email in your Git config appears publicly on commits in a public repository. If you want to keep your personal email private, use your GitHub **noreply email** instead. Find it in GitHub under **Settings → Emails**. It looks like:

```text
12345678+username@users.noreply.github.com
```

Also be careful with screenshots: they can show email addresses, usernames and computer names. Crop them before sharing publicly.

---

## 8. SSH keys: proving who you are to GitHub

### The problem

When you push code to GitHub, GitHub must be sure it is really you. GitHub no longer accepts your account password for Git operations. Instead, you use an **SSH key pair**.

### Public key and private key

An SSH key pair has two parts:

- **Private key** — stays on your computer, in `~/.ssh/id_ed25519`. Never share it with anyone. Not with websites, not in screenshots, not with me.
- **Public key** — safe to share, in `~/.ssh/id_ed25519.pub`. You give this to GitHub.

How it works, simply: GitHub locks a challenge using your public key. Only your private key can unlock it. When your computer unlocks it correctly, GitHub knows it is you — without you ever sending a password or the private key itself.

`ed25519` is the modern, secure type of key. You do not need to understand its mathematics; just know it is the recommended default.

### Generating the key

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

- `ssh-keygen` generates SSH keys.
- `-t ed25519` chooses the key type.
- `-C "..."` adds a comment, usually your email, to help identify the key.

It then asked:

```text
Enter file in which to save the key (/home/username/.ssh/id_ed25519):
```

Pressing **Enter** accepts the default location. Then:

```text
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

A passphrase adds a password on top of the private key. Pressing Enter twice means no passphrase, which is acceptable for learning on your own laptop. Nothing appears while typing a passphrase; that is normal.

Success looked like:

```text
Your identification has been saved in /home/username/.ssh/id_ed25519
Your public key has been saved in /home/username/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:...
The key's randomart image is:
...
```

- The **fingerprint** is a short identifier for your key.
- The **randomart** is a small picture generated from the fingerprint, so humans can visually compare keys. You do not need to memorise either.

### Copying the public key

First attempt:

```bash
cat ~/.ssh/id_ed25519.pub
```

`cat` prints a file’s contents. The public key is one long line starting with `ssh-ed25519`.

Two things went wrong, and both are classic beginner traps:

1. **Ctrl+C does not copy in a Linux terminal.** It means “cancel the current command”. The `^C` marks in the terminal show where Ctrl+C was pressed. To copy selected text in Windows Terminal, use **Ctrl+Shift+C**.
2. **The key was pasted back into the terminal.** Ubuntu tried to run it as a command and said `ssh-ed25519: command not found`. Harmless: the key is text for GitHub’s website, not a command.

The easier method:

```bash
cat ~/.ssh/id_ed25519.pub | clip.exe
```

- `|` is a **pipe**: it sends the output of the left command into the right command.
- `clip.exe` is a Windows program that copies whatever it receives to the Windows clipboard. WSL lets you run Windows programs from Ubuntu, which is why this works.
- Nothing prints, which means it worked. The key is now ready to paste with **Ctrl+V**.

### Adding the key to GitHub — the two Settings trap

GitHub has two different Settings pages:

- **Repository Settings** — controls one repository (its name, collaborators, etc.). This is where you first landed.
- **Account Settings** — controls your whole GitHub account, including SSH keys.

SSH keys belong in account settings:

1. Click your **profile picture** in the top-right of GitHub.
2. Click **Settings**.
3. In the left sidebar, click **SSH and GPG keys**.
4. Click **New SSH key**.
5. Title it something recognisable, such as `WSL Ubuntu laptop`.
6. Paste the public key and click **Add SSH key**.

### Testing SSH

```bash
ssh -T git@github.com
```

- `ssh` connects securely to another computer.
- `-T` means “do not open an interactive terminal”, because GitHub does not give you a shell.
- `git@github.com` is the user and host you connect to.

First time, it asked:

```text
The authenticity of host 'github.com' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This is SSH asking: “You have never connected to this computer before. Do you trust it?” Typing the full word `yes` saves GitHub’s identity in `~/.ssh/known_hosts`, so it will not ask again. If that fingerprint ever changes unexpectedly in future, stop and investigate — it can mean something is intercepting your connection.

Success looked like:

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

The second half is normal. It means: “We know who you are, but you cannot log in and run commands here. You may only use Git.”

If instead you see `Permission denied (publickey)`, the connection reached GitHub but your key was not added to the account, or the wrong key was offered. The fix is to check the key is saved in GitHub account settings and test again.

---

## 9. Creating the repository

On GitHub, you created a repository named **`Devops-Journey`**:

- **Public** — anyone can see it. For learning in public and job hunting, public is what you want.
- README, `.gitignore` and licence were left unchecked at creation, because the README was going to be created from Ubuntu as practice.

A **README.md** is the front page of a repository. GitHub displays it automatically. The `.md` means **Markdown**, a simple text format where `#` makes a heading, `##` a smaller heading, and `-` makes a bullet point.

A **`.gitignore`** file lists files Git should not track, such as secrets or build output. You will use one soon.

---

## 10. Clone, commit and push

### Clone

```bash
git clone git@github.com:username/Devops-Journey.git ~/devops/projects/Devops-Journey
cd ~/devops/projects/Devops-Journey
```

- `git clone` copies a repository from GitHub to your computer, including its history.
- The address `git@github.com:username/Devops-Journey.git` is the SSH address. Using SSH means your key authenticates you, with no password prompt.
- The final path says where to put the copy locally.

Because the repository was empty, Git warned: “You appear to have cloned an empty repository.” Expected, not an error.

### Create the README

```bash
cat > README.md <<'EOF'
# DevOps Journey
...
EOF
```

This is called a **heredoc**. It means: take everything between `<<'EOF'` and the closing `EOF`, and write it into `README.md`. The `>` means “write output into this file, replacing what was there”. Quoting `'EOF'` prevents the shell from trying to interpret special characters inside the text.

### Add, commit, push

```bash
git add README.md
git commit -m "Start DevOps journey: roadmap and Week 1"
git branch -M main
git push -u origin main
```

Step by step:

- `git add README.md` — **stage** the file: tell Git “include this change in the next snapshot”. Staging lets you choose exactly what goes into each commit.
- `git commit -m "..."` — create the snapshot, with a message explaining it. Good commit messages are short, clear and written as actions: “Start DevOps journey”, “Add health-check script”, “Fix Nginx config”.
- `git branch -M main` — name the current branch `main`. A **branch** is a line of development. `main` is the primary branch.
- `git push` — upload your commits to GitHub.
- `origin` — the default nickname for the GitHub copy of the repository.
- `-u origin main` — link your local `main` branch to GitHub’s `main`, so future pushes only need `git push`.

After pushing, refreshing the GitHub page showed the README live, with **1 commit** on the `main` branch. That was Day 1 complete.

### The everyday Git cycle

Memorise this loop; you will use it constantly:

```bash
git status        # what has changed?
git add <file>    # stage the change
git commit -m "Explain the change"
git push          # upload to GitHub
git pull          # download changes from GitHub
```

`git status` is your best friend. Run it whenever you are unsure what state your repository is in. It does not change anything.

---

## 11. Errors met on Day 1, and their fixes

| Error / situation | Meaning | Fix |
|---|---|---|
| `ERROR_ALREADY_EXISTS` from `wsl --install` | WSL/Ubuntu already installed | Do not reinstall; check with `wsl --list --verbose` and use the existing Ubuntu |
| Prompt showed `/mnt/c/WINDOWS/system32` | Ubuntu opened in a Windows folder | `cd ~` to go to your Linux home |
| `lsb-release: command not found` | Wrong spelling; underscore needed | `lsb_release -a` |
| `^C` in terminal | Ctrl+C cancels in Linux; it does not copy | Select text and use Ctrl+Shift+C, or pipe to `clip.exe` |
| `ssh-ed25519: command not found` | Public key pasted into terminal instead of GitHub | Paste the key into GitHub account settings, not the terminal |
| Landed in repository Settings | GitHub has two Settings pages | Profile picture → Settings → SSH and GPG keys |
| “Authenticity of host can't be established” | First SSH connection to GitHub | Type `yes` to trust and remember GitHub |
| “GitHub does not provide shell access” | Normal success message | Nothing to fix; authentication worked |
| “Cloned an empty repository” | Repo had no commits yet | Expected; add files, commit and push |

---

## 12. Command cheat sheet

### Windows / PowerShell

```powershell
wsl --list --verbose            # list Linux distros and versions
wsl -d Ubuntu-24.04             # start Ubuntu 24.04
wsl --set-default Ubuntu-24.04  # make it the default distro
wsl --status                    # WSL status
```

### Linux basics

```bash
pwd                 # where am I?
ls -la              # list files, long format, including hidden
cd ~                # go home
cd ~/devops         # go to your workspace
cd ..               # go up one folder
mkdir -p a/b/c      # create folders, including parents
cat file.txt        # print a file
whoami              # your username
history             # commands you ran before
man ls              # manual for a command (press q to quit)
clear               # clear the terminal screen
```

### Packages

```bash
sudo apt update             # refresh package lists
sudo apt upgrade -y         # install package updates
sudo apt install git -y     # install a package
git --version               # check a tool's version
```

### Git and GitHub

```bash
git status                  # what changed?
git add <file>              # stage a change
git commit -m "message"     # snapshot the staged changes
git push                    # upload commits to GitHub
git pull                    # download commits from GitHub
git log --oneline           # short history of commits
git clone <ssh-address>     # copy a repo from GitHub
ssh -T git@github.com       # test GitHub SSH authentication
```

### Copying from Ubuntu to Windows clipboard

```bash
cat ~/.ssh/id_ed25519.pub | clip.exe
```

---

## 13. Glossary

- **Branch** — a separate line of development in Git. `main` is the primary branch.
- **Clone** — copying a repository from GitHub to your computer.
- **Commit** — a saved snapshot of your project, with a message.
- **Distro** — a complete Linux system built on the Linux kernel, such as Ubuntu.
- **Git** — the version control tool on your computer.
- **GitHub** — the website that hosts Git repositories online.
- **Heredoc** — a shell technique to write multiple lines of text into a file.
- **Kernel** — the core of an operating system.
- **LTS** — Long Term Support release of Ubuntu; stable and supported for years.
- **Markdown** — simple text formatting used in README files.
- **Package** — software Ubuntu can install and update through `apt`.
- **Pipe (`|`)** — sends one command’s output into another command.
- **Private key** — your secret SSH key. Never share it.
- **Public key** — the shareable half of your SSH key pair, given to GitHub.
- **Push / Pull** — upload commits to GitHub / download commits from GitHub.
- **Repository (repo)** — a project folder tracked by Git.
- **SSH** — Secure Shell; a secure way to connect and authenticate to another computer.
- **Stage** — mark changes to be included in the next commit.
- **sudo** — run a command with administrator rights inside Ubuntu.
- **Terminal** — the text window where you type commands.
- **WSL** — Windows Subsystem for Linux; runs Linux inside Windows.

---

## 14. Check your understanding

Try answering these without looking back. Then check the notes.

1. What does WSL stand for, and why do you need it for DevOps?
2. What is the difference between WSL 1 and WSL 2?
3. What is a distro? Name the distros on your machine and say which one you learn in.
4. Why did `wsl --install` fail, and why was that good news?
5. What is the difference between PowerShell and the Ubuntu terminal?
6. Why should your projects live in `~/devops` instead of `/mnt/c/...`?
7. What do `pwd`, `cd`, `ls -la`, `mkdir -p` and `cat` do?
8. What is the difference between `apt update` and `apt upgrade`?
9. What is the difference between Git and GitHub?
10. What is a commit? What does staging mean?
11. What is the difference between a public key and a private key? Which one must never be shared?
12. Why does Ctrl+C not copy text in a Linux terminal? What does it do instead?
13. GitHub has two Settings pages. Which one holds SSH keys?
14. What does `ssh -T git@github.com` test, and what does success look like?
15. Write the everyday Git cycle from memory: status, add, commit, push.

If you can answer most of these, Day 1 has properly sunk in.

---

## 15. What comes next

**Session 2: Permissions and processes**

- Reading permission strings like `rwxr-xr-x`
- `chmod` and `chown`: changing who can read, write and execute files
- Users, groups and `sudo`
- Processes: `ps aux`, `top`, finding and stopping a process
- Services and logs: `systemctl`, `journalctl`
- Disk and memory checks: `df -h`, `free -h`

**Session 3: Text tools and Git workflow**

- Pipes and redirection
- `grep`, `awk`, `sed`, `sort`, `uniq`, `wc`
- Editing files in the terminal
- Branches and pull requests

**Session 4: Your first Bash script**

- Writing `health-check.sh` to report uptime, disk, memory and website status
- Publishing it to your `Devops-Journey` repository
- Writing your Week 1 reflection

### One suggestion

Save these notes into your repository as well, for example as `notes/day-1.md`, and commit and push them. Your future self — and anyone reviewing your GitHub before an interview — will thank you.
