# devops day 01 - creating a linux user with a non-interactive shell

<br>
<br>

- [devops day 01 - creating a linux user with a non-interactive shell](#devops-day-01---creating-a-linux-user-with-a-non-interactive-shell)
  - [1.1 real scenario](#11-real-scenario)
  - [1.2 understanding the requirement](#12-understanding-the-requirement)
  - [1.3 how linux login works internally](#13-how-linux-login-works-internally)
    - [1.3.1 understanding an interactive shell](#131-understanding-an-interactive-shell)
    - [1.3.2 what happens when we change the login shell?](#132-what-happens-when-we-change-the-login-shell)
  - [1.4 creating the user](#14-creating-the-user)
    - [1.4.1 understanding the command](#141-understanding-the-command)
    - [1.4.2 how does `/sbin/nologin` work?](#142-how-does-sbinnologin-work)
  - [1.5 verifying the user creation](#15-verifying-the-user-creation)
    - [1.5.1 check the user entry](#151-check-the-user-entry)
    - [1.5.2 understand the output](#152-understand-the-output)
    - [1.5.3 verify using `getent`](#153-verify-using-getent)
  - [1.6 important system files involved](#16-important-system-files-involved)
    - [1.6.1 `/etc/passwd`](#161-etcpasswd)
    - [1.6.2 `/etc/shadow`](#162-etcshadow)
    - [1.6.3 `/etc/group`](#163-etcgroup)
  - [1.7 why devops teams use non-interactive users](#17-why-devops-teams-use-non-interactive-users)
    - [1.7.1 what does a backup agent need?](#171-what-does-a-backup-agent-need)
  - [1.8 related commands worth exploring](#18-related-commands-worth-exploring)
    - [1.8.1 view user information](#181-view-user-information)
    - [1.8.2 find users configured with non-interactive shells](#182-find-users-configured-with-non-interactive-shells)
    - [1.8.3 create a system service account without a home directory](#183-create-a-system-service-account-without-a-home-directory)
  - [1.9 alternative method: `/bin/false`](#19-alternative-method-binfalse)
    - [1.9.1 example command](#191-example-command)
    - [1.9.2 difference between `nologin` and `false`](#192-difference-between-nologin-and-false)
  - [1.10 practical outcome](#110-practical-outcome)

<br>
<br>

## 1.1 real scenario

in production linux environments, many programs run in the background automatically, such as monitoring agents, backup services, ci/cd runners, container runtimes, and log collectors. these programs need a linux user identity to run.

every running process has a user identity called a **`uid`** (user id). linux uses this identity to decide which files and resources the process can access.

instead of running every service under a normal user account, administrators create dedicated service accounts with limited permissions. this improves security and prevents unnecessary interactive access.

in this practical, we will create a user named **`james`** for a backup agent and prevent it from accessing a normal interactive shell.

<br>




## 1.2 understanding the requirement

the operations team wants us to create a linux user named **`james`** to run a backup agent.

the requirement is simple: the backup service should be able to use this account, but humans should not be able to log in and use it like a normal user.

normally, a linux user might have a shell such as **`/bin/bash`**, which allows them to run commands. but service accounts usually don't need this access.

to achieve this, we will assign **`james`** a non-interactive shell instead of a normal shell.

<br>





## 1.3 how linux login works internally

before creating the user, let's understand what happens when someone logs in to a linux server.

1. the login service, such as ssh, checks the user's credentials.
2. linux looks up the user's account information, usually through **`/etc/passwd`** or another configured account database.
3. linux checks the user's assigned login shell to determine which program to start for the login session.

### 1.3.1 understanding an interactive shell

for a normal user, the shell is usually **`/bin/bash`**.

```bash
/bin/bash
```

when bash starts, the user gets a command prompt like this:

```bash
[user@server ~]$
```

this is called an interactive shell because the user can type commands and interact with the system.

### 1.3.2 what happens when we change the login shell?

- linux starts the program assigned as the login shell rather than automatically providing a normal command prompt.

- we can use this behavior to prevent service accounts like **`james`** from getting interactive shell access.

<br>





## 1.4 creating the user

we can create the user **`james`** with a non-interactive shell using this command:

```bash
sudo useradd james -s /sbin/nologin
```

### 1.4.1 understanding the command

**`sudo`** - run with elevated privileges: **`sudo`** allows us to run a command with the required administrative privileges. creating a user requires these privileges because linux needs to update system account files.

**`useradd`** - create a new user: **`useradd`** creates a new linux user account. it assigns a uid, configures the primary group according to system settings, and adds the account information to the relevant system files. whether a home directory is created depends on the command options and system configuration.

**`james`** - username: this is the name of the user account we want to create. internally, linux identifies users using a numeric uid rather than just their usernames.

for example:

```bash
james -> uid 1002
```

the actual uid may be different on your server. linux uses this numeric id to associate files and processes with the account.

**`-s /sbin/nologin`** - set the login shell: the `-s` option specifies which program should be used as the user's login shell. here, we assign **`/sbin/nologin`** instead of a normal shell such as **`/bin/bash`**.

### 1.4.2 how does `/sbin/nologin` work?

**`nologin`** is a program that displays a message and exits when someone tries to start an interactive login session using this account.

when someone tries to log in as **`james`**:

- the login attempt may pass the initial authentication checks, depending on the account and authentication configuration.
- instead of getting a normal bash prompt, the `nologin` program runs.
- it displays a message and terminates the session.

as a result, the user cannot use a normal interactive shell to execute commands.

the main idea is that we have created a user for the backup agent without giving it normal shell access. however, `nologin` does not automatically block every possible way of accessing the account or prevent authorized services from running under it.

<br>




## 1.5 verifying the user creation

after creating the user, we should verify that the account exists and has the correct shell.

### 1.5.1 check the user entry

run:

```bash
grep james /etc/passwd
```

example output:

```bash
james:x:1002:1002::/home/james:/sbin/nologin
```

the **`/etc/passwd`** file contains user entries separated by colons (`:`).

### 1.5.2 understand the output

the general structure is:

```bash
username:password_placeholder:uid:gid:comment:home_directory:shell
```

let's break down the example:

```bash
james           # username
x               # password information is stored in /etc/shadow
1002            # user id (uid)
1002            # primary group id (gid)
                # comment field is empty
/home/james     # home directory
/sbin/nologin   # assigned login shell
```

the important part is `/sbin/nologin`. it confirms that the account is configured to prevent normal interactive shell access.

### 1.5.3 verify using `getent`

we can also check the account using:

```bash
getent passwd james
```

`getent` looks up the user through the system's configured account databases, which may include local files, ldap, or other sources.

<br>




## 1.6 important system files involved

### 1.6.1 `/etc/passwd`

- stores user account information, such as username, uid, gid, home directory, and login shell.
- despite its name, it does not normally store users' password hashes.

### 1.6.2 `/etc/shadow`

- stores password hashes and password-related information, such as password expiration settings.
- access is restricted because this file contains sensitive account information.

### 1.6.3 `/etc/group`

- stores information about linux groups and their members.
- groups help administrators manage permissions for multiple users together.

<br>




## 1.7 why devops teams use non-interactive users

- this follows an important security principle called the principle of least privilege.
- the idea is simple: a service or user should have only the permissions required to do its job.

### 1.7.1 what does a backup agent need?

a backup agent may need:

- permission to read the files it needs to back up.
- permission to write backup archives to the required location.
- permission to run as a background service or scheduled task.

it usually does not need:

- a normal command prompt.
- interactive login access.
- unnecessary permissions or human access.

by using a dedicated service account with a non-interactive shell, administrators reduce unnecessary access and improve server security.

remember that setting a non-interactive shell is only one security measure. file permissions, group membership, service permissions, and other access controls must also be configured correctly.

<br>




## 1.8 related commands worth exploring

### 1.8.1 view user information

```bash
getent passwd james
```

`getent` queries the system's configured account databases and displays the matching user entry. it is more flexible than checking `/etc/passwd` directly because user information may come from sources such as ldap.

### 1.8.2 find users configured with non-interactive shells

```bash
grep -E 'nologin|false' /etc/passwd
```

- `grep` searches for matching text in a file.
- `-E` enables extended regular expressions.
- `nologin|false` matches entries containing either `nologin` or `false`.

this is a quick way to find accounts that may be configured without a normal shell. however, it searches the entire line, so it may also match text outside the shell field.

### 1.8.3 create a system service account without a home directory

```bash
sudo useradd -r -s /sbin/nologin backup_agent
```

here:

- `-r` creates a system account, typically used for services.
- `-s /sbin/nologin` assigns a non-interactive shell.
- `backup_agent` is the username.

system accounts are commonly used for background services. with this command, a home directory is not normally created unless additional options or system configuration specify otherwise.

<br>




## 1.9 alternative method: `/bin/false`

another option for preventing normal shell access is `/bin/false`.

### 1.9.1 example command

```bash
sudo useradd testuser -s /bin/false
```

### 1.9.2 difference between `nologin` and `false`

| shell           | behavior                                                                       |
| --------------- | ------------------------------------------------------------------------------ |
| `/sbin/nologin` | displays a message explaining that login is unavailable, then exits.           |
| `/bin/false`    | exits immediately with a failure status, usually without displaying a message. |

for service accounts, `/sbin/nologin` is often preferred because it makes the reason for the failed login clearer.

<br>



## 1.10 practical outcome

after running the command:

```bash
sudo useradd james -s /sbin/nologin
```

- the `james` user account is created, provided the command completes successfully.
- the account is configured with `/sbin/nologin` as its login shell.
- the backup service can run under this identity if the required permissions and service configuration are in place.
- normal interactive shell access is prevented.

this is a common practice in production linux environments where background services need their own identities but do not need normal human login access.