# Operating Systems & Linux Basics — Exercises

**TechWorld with Nana · DevOps Bootcamp**

> **Study and lab reference.** Exercises and sample solutions are based on the course material. The supplied scripts are examples, **not yet verified as completed labs on my own machines**. Some scripts intentionally follow the teaching material rather than production best practices; see [Implementation notes](#implementation-notes-before-running-the-scripts).

## Contents

- [Exercise 1: Linux Mint VM](#exercise-1-linux-mint-virtual-machine)
- [Exercise 2: Install Java](#exercise-2-bash-script--install-java)
- [Exercises 3–5: User processes](#exercises-35-user-processes)
- [Exercises 6–7: Start and inspect Node.js application](#exercises-67-start-nodejs-app-and-check-status)
- [Exercises 8–9: Logging and service user](#exercises-89-log-directory-and-service-user)
- [Implementation notes](#implementation-notes-before-running-the-scripts)

---

## Exercise 1: Linux Mint Virtual Machine

**Task:** Create a Linux Mint VM and identify:

1. Linux distribution and version.
2. Package manager (`apt`, `apt-get`, or `yum`).
3. Installed/default CLI text editor (Nano, Vi, Vim).
4. Software Manager / graphical package manager.
5. Shell configured for your current user.

**Useful commands:**

```bash
cat /etc/os-release
command -v apt apt-get yum
command -v nano vi vim
printf 'Current shell: %s\n' "$SHELL"
getent passwd "$USER"
```

**Resources:**

- [Linux Mint downloads](https://linuxmint.com/download.php)
- [Linux Mint installation guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/)
- [Online Linux Mint option referenced in course](https://www.onworks.net/component/content/article?id=65735:free-linux-mint-online)

**My lab results:** _To be completed after running the VM._

---

## Exercise 2: Bash Script — Install Java

**Task:** Use Vim to create a Bash script that installs Java, runs `java -version`, and reports one of three conditions:

1. Java is not installed or cannot be detected.
2. Java is installed but is older than version 11.
3. Java version 11 or newer is installed (success).

**Course solution (reference):**

```bash
#!/bin/bash

apt update
apt install -y default-jre

java_version=$(java -version 2>&1 | grep "java version\|openjdk version" | awk '{print substr($3,2,2)}')

if [ "$java_version" == "" ]
then
    echo Installing Java has failed. No java version found
elif [ "$java_version" == "1." ]
then
    echo An old version of Java installation found
elif [ "$java_version" -ge 11 ]
then
    echo Java version 11 or greater installed successfully
fi
```

The example uses `2>&1` because `java -version` often writes version information to standard error. It uses `awk` to extract characters from the version string. **See the caveat below:** taking two characters is not a fully reliable way to parse all Java versions.

**Lab notes:** Save with Vim (`vim install-java.sh`), make executable (`chmod u+x install-java.sh`), and run with suitable permissions on a disposable lab VM.

---

## Exercises 3–5: User Processes

### Exercise 3 — Show current user's processes

**Task:** Use the `USER` environment variable to print processes belonging to the current user. The exercise suggests `ps aux` and `grep`.

### Exercise 4 — Sort by memory or CPU

**Task:** Prompt the user to choose memory (`m`) or CPU (`c`), then sort the process output accordingly.

### Exercise 5 — Limit the number of processes

**Task:** Ask the user how many results to display and limit the list with `head`.

**Course solution for Exercises 3–5 (reference):**

```bash
#!/bin/bash

echo -n "Would you like to sort the processes output by memory or CPU? (m/c) "
read sortby
echo -n "How many results do you want to display? "
read lines

if [ "$sortby" = "m" ]
then
    ps aux --sort -rss | grep -i `whoami` | head -n "$lines"
elif [ "$sortby" = "c" ]
then
    ps aux --sort -%cpu | grep -i `whoami` | head -n "$lines"
else
    echo "No input provided. Exiting"
fi
```

**Lab notes:** This demonstrates prompts, conditionals, pipes, sorting and output limits. In an improved version, use `ps -u "$USER"` instead of `grep` to select the user accurately, and validate that the count is a positive integer.

---

## Exercises 6–7: Start NodeJS App and Check Status

**Scenario:** A prepared Node.js application uses environment variables and needs to be installed and run on a Linux server.

### Exercise 6 — Install and run the application

The script should:

1. Install Node.js and npm and print their versions.
2. Download this [Node application artifact](https://node-envvars-artifact.s3.eu-west-2.amazonaws.com/bootcamp-node-envvars-project-1.0.0.tgz).
3. Extract the `.tgz` archive.
4. Export `APP_ENV=dev`, `DB_USER=myuser`, `DB_PWD=mysecret`.
5. Change into the extracted `package` directory, execute `npm install`, and start `node server.js` in the background.

The course notes say that the app exits if required variables are missing; a missing `LOG_DIR` generates a warning at this stage.

### Exercise 7 — Verify the running application

Extend the script to print the application process and listening port.

**Course solution for Exercises 6–7 (reference):**

```bash
#!/bin/bash

# prepare environment, install all tools
apt update

echo "install node, npm, curl, wget, net-tools"
apt install -y nodejs npm curl net-tools
sleep 15
echo ""
echo "################"
echo ""

# read user input for log directory
echo -n "Set log directory location for the application (absolute path): "
read LOG_DIRECTORY
if [ -d $LOG_DIRECTORY ]
then
  echo "$LOG_DIRECTORY already exists"
else
  mkdir -p $LOG_DIRECTORY
  echo "A new directory $LOG_DIRECTORY has been created"
fi

# display nodeJS version
node_version=$(node --version)
echo "NodeJS version $node_version installed"

# display npm version
npm_version=$(npm --version)
echo "NPM version $npm_version installed"

echo ""
echo "################"
echo ""

# fetch NodeJS project archive from s3 bucket
wget https://node-envvars-artifact.s3.eu-west-2.amazonaws.com/bootcamp-node-envvars-project-1.0.0.tgz

# extract the project archive to ./package folder
tar zxvf ./bootcamp-node-envvars-project-1.0.0.tgz

# set all needed environment variables
export APP_ENV=dev
export DB_PWD=mysecret
export DB_USER=myuser

# change to package directory
cd package

# install application dependencies
npm install

# start the nodejs application in the background
node server.js &

# display that nodejs process is running
ps aux | grep node | grep -v grep

# display that nodejs is running on port 3000
netstat -ltnp | grep :3000
```

Note that the provided course solution already prompts for a log directory, even though directory configuration is formally introduced in Exercise 8.

---

## Exercises 8–9: Log Directory and Service User

### Exercise 8 — Application log directory

Extend the app startup script to:

1. Accept a log-directory path from the user.
2. Create it if missing, or reuse it if present.
3. Export `LOG_DIR` to its absolute path.
4. Verify that the application writes `app.log` in that directory.

[Example output image from the course](https://uploads.teachablecdn.com/attachments/h2wkTpjnQfeJOt1Ho8Km_node-app-output.png).

### Exercise 9 — Dedicated service user

Extend the script to create an application service user named `myapp` and run the application under that account instead of your ordinary login or the root account.

**Course solution for Exercises 8–9 (reference):**

```bash
#!/bin/bash

# prepare environment, install all tools
apt update
NEW_USER=myapp

echo "install node, npm, curl, wget, net-tools"
apt install -y nodejs npm curl net-tools
sleep 15
echo ""
echo "################"
echo ""

# read user input for log directory
echo -n "Set log directory location for the application (absolute path): "
read LOG_DIRECTORY
if [ -d $LOG_DIRECTORY ]
then
  echo "$LOG_DIRECTORY already exists"
else
  mkdir -p $LOG_DIRECTORY
  echo "A new directory $LOG_DIRECTORY has been created"
fi

# display nodeJS version
node_version=$(node --version)
echo "NodeJS version $node_version installed"

# display npm version
npm_version=$(npm --version)
echo "NPM version $npm_version installed"

echo ""
echo "################"
echo ""

# create new user to run the application and make owner of log dir
useradd $NEW_USER -m
chown $NEW_USER -R $LOG_DIRECTORY

# executing the following commands as new user using 'runuser' command

# fetch NodeJS project archive from s3 bucket
runuser -l $NEW_USER -c "wget https://node-envvars-artifact.s3.eu-west-2.amazonaws.com/bootcamp-node-envvars-project-1.0.0.tgz"

# extract the project archive to ./package folder
runuser -l $NEW_USER -c "tar zxvf ./bootcamp-node-envvars-project-1.0.0.tgz"

# start the nodejs application in the background, with all needed env vars with new user myapp
runuser -l $NEW_USER -c "
    export APP_ENV=dev &&
    export DB_PWD=mysecret &&
    export DB_USER=myuser &&
    export LOG_DIR=$LOG_DIRECTORY &&
    cd package &&
    npm install &&
    node server.js &"

# display that nodejs process is running
ps aux | grep node | grep -v grep

# display that nodejs is running on port 3000
netstat -ltnp | grep :3000
```

---

## Implementation notes before running the scripts

The sections above reproduce the course's example approach for study purposes. Before using them as your own executable lab submissions, consider these improvements:

- **Confirm Linux distribution:** These examples use APT and assume a Debian/Ubuntu/Linux Mint environment. They aren't directly suitable for RPM-based distributions.
- **Check prerequisites and failures:** Prefer `set -euo pipefail` where appropriate and verify install/download steps before continuing. Avoid unnecessary `sleep 15` delays.
- **Parse Java versions reliably:** The `awk substr($3,2,2)` method can misread versions with three-digit majors or unusual version output. Test no Java, old Java and modern Java separately.
- **Avoid process-matching false positives:** `grep -i $(whoami)` may match text other than the process owner. Prefer `ps -u "$USER" -o ... --sort=...` and validate numerical input.
- **Quote shell variables:** For example, use `[ -d "$LOG_DIRECTORY" ]` and `mkdir -p -- "$LOG_DIRECTORY"` to safely handle paths with spaces.
- **Don't use real credentials in source control:** `DB_PWD=mysecret` is an illustrative value from the exercise. Use protected configuration/secret injection for real credentials.
- **Use a supported Node.js runtime:** The distribution package may be too old for the downloaded application's dependencies. Check `node --version` and the application's engine requirements.
- **Avoid blindly running downloaded archives:** Inspect the artifact and its contents before installing dependencies or executing code.
- **Run application as an unprivileged service user:** Ensure directory access, ownership, and log permissions are correct. Handle an existing `myapp` user idempotently.
- **Verify actual service state:** Check both the process and listening socket (for example `ss -ltnp`), and ideally make an HTTP health request. For persistent services, consider systemd rather than `node server.js &`.

### Suggested evidence to add after completing each lab

For each exercise, record: the VM distribution, commands executed, screenshots or terminal output, issues encountered, troubleshooting, and the final verified result. Avoid committing passwords, private keys or other secrets.
