# Linux Commands & Shell Scripting — DevOps Bootcamp Notes

Personal study reference for the **Operating Systems & Linux Basics** module of the TechWorld with Nana DevOps Bootcamp. Commands are grouped by task for quick revision. Replace names and paths in angle brackets with your own values.

> **Safety:** Test destructive commands in a lab first. Avoid `chmod 777`, don't publish credentials or private SSH keys, and never paste real passwords into tracked files.

## 1. Basic commands and navigation

| Command | Purpose |
|---|---|
| `clear` | Clear terminal display |
| `pwd` | Print working directory |
| `ls` | List files and directories |
| `ls -la` | Long listing, including hidden files |
| `ls -R <directory>` | List directory recursively |
| `cd <directory>` | Enter directory |
| `cd ..` / `cd ../..` | Move up one / two levels |
| `cd ~` | Go to home directory |
| `cd /usr/local/bin` | Navigate using an absolute path |
| `ls /etc/network` | List a particular directory |
| `history` | Show command history |
| `history 20` | Show recent history (shell-dependent) |
| `Ctrl+R` | Search shell history |
| `Ctrl+C` | Interrupt a running command |
| `Ctrl+Shift+V` | Paste into many Linux terminals |

### File and directory operations

```bash
mkdir demo
cd demo
touch notes.txt
cat notes.txt
cp notes.txt notes-copy.txt
mv notes-copy.txt renamed-notes.txt
rm renamed-notes.txt
cd ..
rmdir demo             # Works only if directory is empty
# rm -r demo           # CAUTION: removes directory contents recursively
```

Use `cp -r source-dir target-dir` to copy a directory and its contents. Use `mv oldname newname` to rename or move items.

## 2. System information

```bash
uname -a                # Kernel and system information
cat /etc/os-release     # Distribution information
lscpu                   # CPU architecture and details
lsmem                   # Memory range information
free -h                 # Available/used memory in readable units
```

## 3. Package management (Ubuntu/Debian)

```bash
sudo apt update                  # Refresh package index
apt search nginx                 # Find available packages
sudo apt install nginx           # Install a package
sudo apt install curl vim        # Install multiple packages
sudo apt remove nginx            # Remove a package
sudo apt-get install nginx       # Alternative package manager command
sudo snap install <snap-name>    # Install a Snap package
```

`apt update` refreshes package metadata; it does not upgrade all installed packages.

## 4. Editing files with Vim

```bash
vim notes.txt
```

| Vim keys | Action |
|---|---|
| `i` | Enter Insert mode |
| `Esc` | Return to Normal mode |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `dd` | Delete current line |
| `10dd` | Delete 10 lines |
| `u` | Undo |
| `A` | Append at end of line |
| `0` / `$` | Beginning / end of line |
| `12G` | Go to line 12 |
| `/pattern` | Search forward |
| `n` / `N` | Next / previous search match |
| `:%s/old/new/g` | Replace all occurrences in file |

## 5. Users, groups and permissions

User and group metadata is stored in `/etc/passwd`, `/etc/shadow` and `/etc/group`. Never commit the contents of `/etc/shadow`.

```bash
sudo adduser exampleuser                 # Create user interactively
sudo passwd exampleuser                  # Change user's password
su - exampleuser                         # Switch user
sudo groupadd devops                     # Create group
sudo usermod -aG devops exampleuser      # Add to supplementary group, keep others
groups exampleuser                        # Display memberships
sudo gpasswd -d exampleuser devops       # Remove from group
ls -l                                     # Show ownership and permissions
sudo chown exampleuser:devops notes.txt  # Change owner and group
sudo chgrp devops notes.txt              # Change group
chmod u+x script.sh                      # Make executable by owner
chmod g-w config.yaml                    # Remove group write
chmod 740 script.sh                      # Owner rwx; group r; others none
usermod -aG sudo somto                   # Give somto a sudo access
```

**Permission values:** read = 4, write = 2, execute = 1. For example, `750` gives the owner `rwx`, group `r-x`, and others no permissions. Avoid `chmod 777` in normal practice.

## 6. Pipes, filtering and redirection

```bash
ls /usr/bin | less                  # Paginate output
history | grep sudo                # Filter history (may contain secrets)
grep -n 'port' config.yaml         # Search file with line numbers
history | grep sudo > commands.txt # Overwrite output file
history | grep sudo >> commands.txt # Append to output file
```

`|` sends standard output to the next command; `>` overwrites a file; `>>` appends. `less` exits with `q`.

## 7. Introductory Bash scripting

Create `setup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Set up and configure server"
config_dir="${1:-config}"

if [[ -d "$config_dir" ]]; then
  echo "Configuration directory exists: $config_dir"
else
  mkdir -p "$config_dir"
  touch "$config_dir/config.sh"
  echo "Created configuration directory: $config_dir"
fi
```

Run:

```bash
chmod u+x setup.sh
./setup.sh ./config
# or: bash setup.sh ./config
```

### Variables, arguments, conditions

```bash
name="somto"
echo "Hello, $name"
echo "Number of arguments: $#"
echo "First argument: ${1:-none}"

if [[ "${1:-}" == "admin" ]]; then
  echo "Admin mode"
elif [[ "${1:-}" == "devops" ]]; then
  echo "DevOps mode"
else
  echo "Unknown mode"
fi
```

### Loops and functions

```bash
for item in "$@"; do
  echo "Item: $item"
done

score_sum() {
  local sum=0 score
  while true; do
    read -r -p "Enter a whole number (q to quit): " score
    [[ "$score" == "q" ]] && break
    [[ "$score" =~ ^[0-9]+$ ]] || { echo "Enter a number"; continue; }
    sum=$((sum + score))
    echo "Total: $sum"
  done
}

create_file() {
  local filename="$1"
  touch -- "$filename"
  echo "Created: $filename"
}
```

**Security:** Never echo user-entered passwords or commit passwords to scripts. For sensitive prompts, use `read -r -s -p 'Password: ' password` and manage secrets appropriately.

## 8. Environment variables

```bash
printenv                    # Display environment (may contain secrets)
printenv HOME               # Print one variable
echo "$USER"               # Expand variable
export APP_ENV=development  # Set for current shell and child processes
unset APP_ENV               # Remove it
printf '%s\n' "$PATH"     # Display executable search path
export PATH="$PATH:$HOME/bin"
```

Shell startup files such as `~/.bashrc` can set user-specific environment variables; `/etc/environment` is a system-level configuration file. Apply changes to Bash configuration with `source ~/.bashrc` (not `.bashcrc`). **Do not store real secrets in public repositories or plaintext startup files.**

## 9. Networking and process inspection

```bash
ip -br addr                  # Network interface addresses
ip route                     # Routing table
ping -c 4 1.1.1.1            # Test IP connectivity
nslookup example.com         # DNS lookup (package may be required)
ss -tulnp                    # Listening TCP/UDP sockets
ps aux                       # Show running processes
```

`ifconfig` and `netstat` are legacy tools; prefer `ip` and `ss` for most modern Linux systems.

## 10. SSH: remote access

```bash
ssh user@192.168.56.102            # Connect to a lab VM (example IP)
ssh-keygen -t ed25519 -C "lab-key" # Create a modern SSH key pair
ssh -i ~/.ssh/id_ed25519 user@192.168.56.102
scp /mnt/c/Users/somto/IdeaProjects/java-react-example/build/libs/java-react-example.jar root@serveraddress:/root
```

- `~/.ssh/known_hosts` records server host keys for server identity checks.
- `~/.ssh/authorized_keys` on the remote host lists public keys allowed to authenticate.
- **Never commit a private key** such as `id_ed25519` or `id_rsa` to Git.

## 11. Learning notes and further practice

- Practise file creation, navigation, package installation and permissions in a disposable VM.
- Write and test Bash scripts using non-sensitive sample data.
- Configure two VMs on a host-only network and practise SSH connectivity.
- Use `man <command>` and `<command> --help` to check syntax.
- Document troubleshooting with the command, observed output, cause and fix.

---

*Study notes adapted and reorganised from the Operating Systems & Linux Basics module. Examples have been clarified and some commands corrected for safe modern Linux usage.*
