# devops day 04 — setting executable permissions on a script

- [devops day 04 — setting executable permissions on a script](#devops-day-04--setting-executable-permissions-on-a-script)
  - [4.1 real scenario](#41-real-scenario)
  - [4.2 understanding the requirement](#42-understanding-the-requirement)
  - [4.3 checking current permissions](#43-checking-current-permissions)
  - [4.4 understanding linux permission structure](#44-understanding-linux-permission-structure)
    - [4.4.1 file type](#441-file-type)
    - [4.4.2 owner, group, and others](#442-owner-group-and-others)
    - [4.4.3 understanding the `+` symbol](#443-understanding-the--symbol)
  - [4.5 granting execute permission](#45-granting-execute-permission)
  - [4.6 verifying the permission change](#46-verifying-the-permission-change)
  - [4.7 understanding numeric permissions](#47-understanding-numeric-permissions)
  - [4.8 why linux does not make files executable by default (umask explanation)](#48-why-linux-does-not-make-files-executable-by-default-umask-explanation)
  - [4.9 common permission scenarios in devops](#49-common-permission-scenarios-in-devops)
  - [4.10 additional useful commands](#410-additional-useful-commands)
  - [4.11 understanding access control lists (acl) in linux](#411-understanding-access-control-lists-acl-in-linux)
    - [4.11.1 checking existing acl permissions](#4111-checking-existing-acl-permissions)
    - [4.11.2 granting permissions to a specific user](#4112-granting-permissions-to-a-specific-user)
    - [4.11.3 understanding the acl mask](#4113-understanding-the-acl-mask)
    - [4.11.4 removing acl permissions](#4114-removing-acl-permissions)
    - [4.11.5 understanding the plus (+) symbol in ls -l](#4115-understanding-the-plus--symbol-in-ls--l)
  - [4.12 understanding special permissions in linux](#412-understanding-special-permissions-in-linux)
    - [4.12.1 setuid — execute a program with the file owner's privileges](#4121-setuid--execute-a-program-with-the-file-owners-privileges)
    - [4.12.2 setgid — use the file's group identity](#4122-setgid--use-the-files-group-identity)
    - [4.12.3 sticky bit — protect files in shared directories](#4123-sticky-bit--protect-files-in-shared-directories)
  - [4.13 understanding how special permissions appear in ls -l](#413-understanding-how-special-permissions-appear-in-ls--l)
  - [4.14 numeric values for special permissions](#414-numeric-values-for-special-permissions)
  - [4.15 practical troubleshooting: when permissions look correct but access fails](#415-practical-troubleshooting-when-permissions-look-correct-but-access-fails)


## 4.1 real scenario

in linux, every file has permissions that control who can read, modify, or execute it. these permissions are especially important when working with automation scripts, such as backup scripts, monitoring scripts, and deployment scripts.

in this practical, a shell script named `xfusioncorp.sh` is available on app server 2, but it cannot be executed because it does not have execute permission.

our task is to allow all users to execute the script by updating its permissions.

<br>




## 4.2 understanding the requirement

a shell script is a text file containing commands. even if the script is written correctly, linux normally requires execute permission to run it directly.

this is part of linux's security model. newly created files do not receive execute permission by default, which helps prevent accidental execution of files.

before changing the permissions, we should check the file's current permission settings.

<br>




## 4.3 checking current permissions

run the following command:

```bash
ls -l /tmp/xfusioncorp.sh
```

example output:

```bash
-rw-r--r-- 1 root root 1200 Apr 10 12:00 /tmp/xfusioncorp.sh
```

the `ls` command lists files, and `-l` displays detailed information about them.

here's what the output means:

- `-rw-r--r--` — file type and permissions.
- `1` — number of hard links.
- first `root` — file owner.
- second `root` — file group.
- `1200` — file size in bytes.
- `Apr 10 12:00` — last modification date and time.
- `/tmp/xfusioncorp.sh` — file path.

notice that the permission string does not contain any `x` characters, meaning execute permission has not been granted.

if we try to execute the script directly:

```bash
./xfusioncorp.sh
```

linux will normally return:

```bash
Permission denied
```

assuming the file's other access conditions are satisfied, adding execute permission will resolve this particular issue.

<br>




## 4.4 understanding linux permission structure

let's understand the permission string:

```bash
-rwxr-xr-x
```

it contains the file type followed by three groups of permissions.



<br>

### 4.4.1 file type

the first character identifies the type of file:

- `-` — regular file.
- `d` — directory.
- `l` — symbolic link.



<br>

### 4.4.2 owner, group, and others

the next nine characters are divided into three groups.

```
rwx   r-x   r-x
 |     |     |
owner group others
```

- owner: permissions for the user who owns the file.
- group: permissions for users belonging to the file's group.
- others: permissions for everyone else.

the permission characters mean:

- `r` — read the file.
- `w` — modify the file.
- `x` — execute the file.
- `-` — permission is not granted.

for example, `r-x` means the user can read and execute the file but cannot modify it.



<br>

### 4.4.3 understanding the `+` symbol

sometimes, `ls -l` displays a `+` after the permission string. this indicates that access control lists (acls) are present, allowing additional permissions beyond the standard owner, group, and others model.

to inspect them, run:

```bash
getfacl /tmp/xfusioncorp.sh
```

this displays the file's acl entries, which can help explain access permissions that are not obvious from `ls -l` alone.

<br>




## 4.5 granting execute permission

to allow all users to execute the script, run:

```bash
sudo chmod a+x /tmp/xfusioncorp.sh
```

let's break down the command.

- `sudo` — runs the command with administrative privileges.
- `chmod` — changes file permission settings.
- `a` — represents all permission categories: owner, group, and others.
- `+` — adds a permission without removing existing permissions.
- `x` — represents execute permission.

so, `a+x` means add execute permission for the owner, group, and others while keeping the existing permissions unchanged.

another option is:

```bash
sudo chmod 755 /tmp/xfusioncorp.sh
```

this sets the permissions to `rwxr-xr-x`. the owner can read, modify, and execute the file, while the group and others can read and execute it.

unlike `a+x`, `755` sets the complete permission pattern, replacing the existing standard permission bits.

<br>




## 4.6 verifying the permission change

after updating the permissions, check the file again:

```bash
ls -l /tmp/xfusioncorp.sh
```

expected output:

```bash
-rwxr-xr-x 1 root root 1200 Apr 10 12:00 /tmp/xfusioncorp.sh
```

now the permission string contains `x` for the owner, group, and others, confirming that all three categories have execute permission.

you can then execute the script using:

```bash
/tmp/xfusioncorp.sh
```

if the script still fails, check its shebang, interpreter availability, file contents, and whether the filesystem is mounted with the `noexec` option.

<br>



## 4.7 understanding numeric permissions

linux permissions can also be represented using numbers.

each permission has a numeric value:

| permission    | value |
| ------------- | ----- |
| read (`r`)    | 4     |
| write (`w`)   | 2     |
| execute (`x`) | 1     |

we add these values to calculate each permission group.

for example:

- `rwx` = 4 + 2 + 1 = 7
- `r-x` = 4 + 0 + 1 = 5
- `r--` = 4 + 0 + 0 = 4

therefore:

```bash
rwxr-xr-x = 755
```

and the equivalent command is:

```bash
sudo chmod 755 /tmp/xfusioncorp.sh
```

remember that the three digits represent owner, group, and others, respectively.

<br>



## 4.8 why linux does not make files executable by default (umask explanation)

linux follows a secure-by-default approach. when a file is created, the system does not automatically assume that it should be executed as a program.

for example, a downloaded file might contain a malicious script. if every new file automatically received execute permission, accidental execution would become easier.

this is why administrators must explicitly grant execute permission when a script needs to run.

the default permissions are also affected by the user's `umask`, which removes selected permission bits when new files and directories are created.

for example, a common `umask` value is `022` (means remove write permission for group and others). this results in:

```
new files:       644 (rw-r--r--)
new directories: 755 (rwxr-xr-x)
```

a `umask` of `027` typically results in:

```
new files:       640 (rw-r-----)
new directories: 750 (rwxr-x---)
```

the `umask` does not normally add execute permission to newly created regular files.

actual meaning of umask is that it specifies which permission bits to remove from the default permissions. for example, a `umask` of `022` removes write permission for group and others, resulting in files that are readable by everyone but only writable by the owner.

how to check umask value:

```bash

umask
```

how to update umask value:

```bash

umask 027 # removed write permission for group and all permissions for others. new files will be created with 640 and new directories with 750.

# this is temporary and only applies to the current shell session. to make it permanent, add the command to the user's shell configuration file (e.g., ~/.bashrc or ~/.profile).
# and if we add it in users ~/.bashrc file, it will be applied to all future shell sessions for that user.
```



<br>



## 4.9 common permission scenarios in devops

application scripts

```bash
chmod 755 deploy.sh
```

the owner can modify and execute the script, while others can read and execute it.

sensitive scripts

```bash
chmod 700 backup.sh
```

only the owner can read, modify, and execute the script.

shared scripts

```bash
chmod 775 tool.sh
```

the owner and group can read, modify, and execute the script, while others can read and execute it.

choose permissions based on who actually needs access. making a script executable for everyone does not mean everyone should also be allowed to modify it.

there is also one other permission that we can grant is s etuid permission. this is a special permission that allows a user to execute a file with the permissions of the file's owner. it is represented by an `s` in the owner's execute position. how it works is that when a user runs a program with setuid, the program runs with the privileges of the file's owner, rather than the privileges of the user who executed it. this can be useful for certain administrative tasks, but it can also introduce security risks if not managed carefully.

here is how we can grant setuid permission to a script:

```bash
sudo chmod u+s /tmp/xfusioncorp.sh
```

<br>



## 4.10 additional useful commands

check file permissions and ownership

```bash
ls -l /tmp/xfusioncorp.sh
```

change file ownership

```bash
sudo chown user:group /tmp/xfusioncorp.sh
```

this changes the file's owner and group to the specified user and group.

remove execute permission for everyone

```bash
sudo chmod a-x /tmp/xfusioncorp.sh
```

this removes execute permission from the owner, group, and others.

run a script explicitly using bash

```bash
bash /tmp/xfusioncorp.sh
```

this runs the script through bash without requiring the file itself to have execute permission, provided the user can read the file. it does not change the file's permissions.


<br>



## 4.11 understanding access control lists (acl) in linux

so far, we have learned how to manage permissions using `chmod`. linux normally uses three permission categories: **owner, group, and others**. but what if we want to give a specific user access to a file without changing its ownership or granting access to the entire group?

this is where **access control lists (acls)** become useful.

for example, imagine that `backup.sh` is owned by `root`, and only the owner can modify it. now, a user named `james` needs permission to read and execute the script, but we don't want to change the file's owner or give these permissions to everyone.

instead of changing the standard permissions, we can use an acl to grant access specifically to `james`.


<br>


### 4.11.1 checking existing acl permissions

to check the current permissions and ownership of a file, run:

```bash
ls -l /tmp/backup.sh
```

to see the complete acl configuration, run:

```bash
getfacl /tmp/backup.sh
```

example output:

```bash
# file: tmp/backup.sh
# owner: root
# group: root
user::rwx
group::r-x
other::---
```

here, `user::rwx` represents the permissions of the file owner, `group::r-x` represents the owning group's permissions, and `other::---` means everyone else has no permissions.


<br>


### 4.11.2 granting permissions to a specific user

suppose we want to allow `james` to read and execute the script without changing its ownership.

run:

```bash
sudo setfacl -m u:james:rx /tmp/backup.sh

# for multiple users, we can use a comma-separated list:
sudo setfacl -m u:james:rx,u:sarah:rx /tmp/backup.sh
```

let's understand the command:

- `setfacl` — modifies access control lists.
- `-m` — modifies or adds an acl entry.
- `u:james:rx` — grants read and execute permissions to the user `james`.
- `/tmp/backup.sh` — the file whose permissions we want to modify.

after this command, `james` receives read and execute access to the file, subject to the effective permissions and other access restrictions.

to verify the change, run:

```bash
getfacl /tmp/backup.sh
```

you may see entries like these:

```bash
user::rwx
user:james:r-x
group::r-x
mask::r-x
other::---
```

the entry `user:james:r-x` is the permission specifically assigned to `james`.


<br>


### 4.11.3 understanding the acl mask

one important concept in acls is the **mask**. it defines the maximum effective permissions available to named users, named groups, and the owning group.

for example:

```bash
user:james:rwx
mask::r-x
```

although the acl entry grants `james` `rwx`, the mask limits his effective permissions to `r-x`. this means he can read and execute the file but cannot modify it through that permission entry.

to view the effective permissions, check the output of:

```bash
getfacl /tmp/backup.sh
```

if a mask limits an entry, the output may show a comment such as `#effective:r-x`.

remember that the mask does not limit the file owner's permissions or the `other` entry. also, the effective permissions of a named user are determined by that user's matching acl entry and the mask.

so to update mask permissions, we can run:

```bash
sudo setfacl -m m::rwx /tmp/backup.sh
```

<br>



### 4.11.4 removing acl permissions

if `james` no longer needs access, remove his specific acl entry using:

```bash
sudo setfacl -x u:james /tmp/backup.sh
```

here, `-x` removes the specified acl entry, while `u:james` identifies the user entry to remove.

to remove all extended acl entries from the file, run:

```bash
sudo setfacl -b /tmp/backup.sh
```

be careful with `-b`, because it removes all extended acl entries from the file, not just the entry belonging to `james`. the standard owner, group, and others permissions remain.


<br>


### 4.11.5 understanding the plus (+) symbol in ls -l

when a file has an extended acl, `ls -l` commonly displays a `+` after the permission string.

for example:

```bash
-rwxr-x---+ 1 root root 1200 Apr 10 12:00 /tmp/backup.sh
```

the `+` indicates that additional acl information is present. use `getfacl` to see exactly which users or groups have additional permissions.

**important:** the `+` does not tell you whether the extra permissions are more or less restrictive. always inspect the acl entries to understand the actual access.

<br>



## 4.12 understanding special permissions in linux

apart from the normal read, write, and execute permissions, linux provides three special permission bits:

- **setuid** — mainly allows an executable program to run with the file owner's effective user id.
- **setgid** — allows an executable program to run with the file's group identity; on directories, it makes newly created entries inherit the directory's group.
- **sticky bit** — commonly used on shared directories to prevent users from deleting or renaming files belonging to other users.

these permissions are useful in specific situations, but they must be used carefully because they affect how access and ownership work.


<br>

### 4.12.1 setuid — execute a program with the file owner's privileges

normally, when a user executes a program, it runs with that user's identity. with the setuid bit enabled, an executable program can run with the effective user id of the file's owner.

for example, some system utilities use setuid so ordinary users can perform a narrowly defined operation that requires additional privileges.

to view a common example, run:

```bash
ls -l /usr/bin/passwd
```

on many linux systems, the output contains an `s` in the owner's execute position, similar to:

```bash
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

the `s` indicates that setuid is enabled along with the owner's execute permission.

to enable setuid on an executable file, the command is:

```bash
sudo chmod u+s /path/to/program
```

here, `u+s` enables the setuid bit for the file owner.

to remove it, run:

```bash
sudo chmod u-s /path/to/program
```

**important security note:** do not enable setuid on ordinary shell scripts such as `backup.sh`. Linux generally ignores the setuid bit on interpreted scripts, and setting it does not safely make the script run as its owner. setuid is mainly intended for carefully designed executable programs, and a vulnerable setuid program can create a serious security risk.


<br>


### 4.12.2 setgid — use the file's group identity

setgid behaves differently depending on whether it is applied to an executable file or a directory.

**on executable files:** setgid allows the program to run with the file's group identity as its effective group id, subject to system and filesystem rules.

**on directories:** setgid makes newly created files and subdirectories inherit the directory's group rather than simply using the creator's normal default group.

this is particularly useful when multiple team members work with shared scripts or deployment files.

for example, suppose the devops team uses a shared directory:

```bash
sudo mkdir -p /opt/devops/shared
sudo chgrp devops /opt/devops/shared
sudo chmod 2775 /opt/devops/shared # 2775: rwxrwsr-x; how: 2=setgid, 7=owner permissions, 7=group permissions, 5=others permissions
```

here:

- `mkdir -p` creates the directory if it does not already exist.
- `chgrp devops` assigns the directory's group to `devops`.
- `2775` sets `rwxrwsr-x` permissions: the leading `2` enables setgid, `7` gives the owner full permissions, and `75` gives the group read/execute permissions plus the appropriate owner/group permissions represented by the three digits.

more precisely, `2775` means owner `rwx`, group `rwx`, and others `r-x`. the group execute position displays `s` because setgid is enabled.

new files created inside this directory inherit the `devops` group, which helps keep shared project files organized.

to enable setgid separately, use:

```bash
sudo chmod g+s /opt/devops/shared
```

to remove setgid, use:

```bash
sudo chmod g-s /opt/devops/shared
```

remember that setgid controls group inheritance on directories; it does not automatically make every new file group-writable. group write access also depends on the permissions used when the file is created.



<br>

### 4.12.3 sticky bit — protect files in shared directories

the sticky bit is commonly used on directories where multiple users can create files.

a well-known example is `/tmp`, where many users and services store temporary files.

check its permissions using:

```bash
ls -ld /tmp
```

you may see:

```bash
drwxrwxrwt 10 root root ... /tmp
```

the `t` in the final permission position indicates that the sticky bit is enabled.

it allows users to create files in a shared writable directory while generally preventing them from deleting or renaming files belonging to other users. the file owner, directory owner, and root can still remove or rename entries, subject to the applicable system permissions.

to enable the sticky bit on a directory, run:

```bash
sudo chmod +t /opt/devops/shared
```

to remove it, run:

```bash
sudo chmod -t /opt/devops/shared
```

be careful when removing the sticky bit from shared directories such as `/tmp`, because doing so can allow users to delete or rename other users' files when the directory permissions otherwise permit it.


<br>



## 4.13 understanding how special permissions appear in ls -l

special permissions are displayed using `s`, `S`, `t`, or `T` in the permission string.

| symbol | meaning | how it looks like in rwx |
|---|---|---|
| `s` in the owner's execute position | setuid is enabled and owner execute is also enabled | `-rwsr-xr-x` |
| `S` in the owner's execute position | setuid is enabled, but owner execute is not enabled | `-rwxr-xr-x` |
| `s` in the group's execute position | setgid is enabled and group execute is also enabled | `-rwxr-sr-x` |
| `S` in the group's execute position | setgid is enabled, but group execute is not enabled | `-rwxr--r-x` |
| `t` in the others' execute position | sticky bit is enabled and others execute is also enabled | `-rwxr-xr-t` |
| `T` in the others' execute position | sticky bit is enabled, but others execute is not enabled | `-rwxr-xr--` |

for example:

```bash
-rwsr-xr-x  # setuid
-rwxr-sr-x  # setgid on an executable
drwxrwxrwt  # sticky bit on a directory
```

uppercase `S` or `T` does not mean the special permission is disabled. it means the special bit is set while the corresponding execute bit is not set.

<br>




## 4.14 numeric values for special permissions

special permissions can also be represented numerically.

| special permission | numeric value |
|---|---:|
| setuid | 4 |
| setgid | 2 |
| sticky bit | 1 |

these values are added as a separate leading digit before the normal owner, group, and others permission digits.

for example:

```bash
sudo chmod 4755 program
```

this sets setuid and normal permissions of `755`.

```bash
sudo chmod 2775 /opt/devops/shared
```

this sets setgid and normal permissions of `775`.

```bash
sudo chmod 1777 /tmp/example
```

this sets the sticky bit and normal permissions of `777`.

the leading digit controls the special permission, while the remaining three digits control the usual owner, group, and others permissions.

<br>




## 4.15 practical troubleshooting: when permissions look correct but access fails

sometimes a file appears to have the correct permissions, but a user still cannot access it. in such cases, check the full permission path rather than looking only at the file itself.

**1. check standard permissions and ownership**

```bash
ls -l /tmp/backup.sh
```

**2. check acl entries and effective permissions**

```bash
getfacl /tmp/backup.sh
```

**3. check directory permissions**

a user needs execute permission on each parent directory to traverse the path. for example:

```bash
namei -l /tmp/backup.sh
```

this displays the permissions of the directories and file along the path.

**4. check whether the filesystem is mounted with noexec**

```bash
findmnt -T /tmp/backup.sh -o TARGET,OPTIONS
```

if the relevant mount has the `noexec` option, executing a script directly may fail even when its permission bits include `x`. running it through an interpreter may behave differently, depending on the mount and other security controls.

**5. check additional security controls**

if the permissions and acl appear correct, investigate other restrictions such as SELinux, AppArmor, or filesystem and container policies.

**the main idea:** `chmod` manages standard permission bits and special permission bits, while `setfacl` lets us grant additional permissions to specific users or groups. understanding both helps us troubleshoot access issues without unnecessarily making files accessible to everyone.