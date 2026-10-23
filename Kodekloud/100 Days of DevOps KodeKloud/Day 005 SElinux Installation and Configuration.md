# devops day 05 — installing selinux tools and configuring selinux

- [devops day 05 — installing selinux tools and configuring selinux](#devops-day-05--installing-selinux-tools-and-configuring-selinux)
  - [5.1 real scenario](#51-real-scenario)
  - [5.2 understanding the requirement](#52-understanding-the-requirement)
  - [5.3 what is selinux?](#53-what-is-selinux)
  - [5.4 installing selinux packages](#54-installing-selinux-packages)
    - [5.4.1 understanding the packages](#541-understanding-the-packages)
    - [5.4.2 what if a package is not found?](#542-what-if-a-package-is-not-found)
  - [5.5 modifying the selinux configuration](#55-modifying-the-selinux-configuration)
    - [5.5.1 understanding the available modes](#551-understanding-the-available-modes)
  - [5.6 why a reboot is required](#56-why-a-reboot-is-required)
  - [5.7 troubleshooting an empty configuration file](#57-troubleshooting-an-empty-configuration-file)
  - [5.8 checking selinux status](#58-checking-selinux-status)
  - [5.9 useful selinux commands](#59-useful-selinux-commands)
  - [5.10 why selinux matters in devops](#510-why-selinux-matters-in-devops)
  - [5.11 real-world scenario: configuring selinux for a custom home directory](#511-real-world-scenario-configuring-selinux-for-a-custom-home-directory)
    - [5.11.1 understanding the problem](#5111-understanding-the-problem)
    - [5.11.2 checking normal linux permissions](#5112-checking-normal-linux-permissions)
    - [5.11.3 checking the selinux context](#5113-checking-the-selinux-context)
    - [5.11.4 finding the correct selinux context](#5114-finding-the-correct-selinux-context)
    - [5.11.5 configuring the custom home-directory path](#5115-configuring-the-custom-home-directory-path)
    - [5.11.6 applying the correct contexts with restorecon](#5116-applying-the-correct-contexts-with-restorecon)
    - [5.11.7 verifying the result](#5117-verifying-the-result)
    - [5.11.8 troubleshooting if the user still cannot access the home directory](#5118-troubleshooting-if-the-user-still-cannot-access-the-home-directory)
    - [5.11.9 the key takeaway](#5119-the-key-takeaway)


## 5.1 real scenario

in enterprise linux distributions such as rhel, rocky linux, alma linux, and centos, selinux (security-enhanced linux) provides an additional layer of security.

normal linux permissions control access based on the file owner, group, and others. selinux adds another layer by using security policies to control how processes access files, services, and other resources.

in this practical, we need to install the selinux management tools and configure the system so that selinux will be disabled after the next reboot.

<br>




## 5.2 understanding the requirement

the task involves three steps:

- install the required selinux packages.
- update the selinux configuration file.
- ensure selinux is disabled after the next reboot.

although selinux improves security, administrators may need to disable it temporarily for specific troubleshooting or testing tasks. however, disabling it reduces system protection, so permissive mode is often a better option when the goal is only to investigate access issues.

<br>




## 5.3 what is selinux?

selinux stands for security-enhanced linux. it implements a security model called mandatory access control (mac).

traditional linux permissions use discretionary access control (dac), where access is mainly determined by file ownership and permission bits. selinux adds policy-based restrictions that can apply even when traditional permissions allow access.

for example, an apache web server might have permission to read a file under `/home/user`, but selinux can still block access if its security policy does not allow the web server to read that file.

this provides an extra layer of protection, even if an application is compromised or has more traditional permissions than it should.

<br>




## 5.4 installing selinux packages

on rhel-based systems, the required packages can be installed using:

```bash
sudo yum install policycoreutils selinux-policy -y
```

here, `sudo` runs the command with administrative privileges, `yum install` installs packages from configured repositories, and `-y` automatically confirms installation prompts.

`yum` is commonly associated with older rhel-based systems, while modern systems generally use `dnf`.


<br>


### 5.4.1 understanding the packages

`policycoreutils`

provides tools for managing and troubleshooting selinux, including commands such as:

- `sestatus` — check selinux status.
- `setenforce` — switch between enforcing and permissive modes.
- `restorecon` — restore default selinux file contexts.

additional management utilities may require separate packages, depending on the distribution and version.

`selinux-policy`

provides selinux policy files that define which actions are allowed or denied. the installed policy determines how processes can access files and other system resources.

<br>


### 5.4.2 what if a package is not found?

package names can differ between linux distributions and versions. for example, older systems may provide `policycoreutils-python`, while newer systems commonly use different package names.

check which packages are available using:

```bash
yum search policycoreutils
```

or:

```bash
dnf search policycoreutils
```

on ubuntu-based systems, you can search using:

```bash
apt search policycoreutils
```

always verify package availability for the specific distribution you are using.

<br>




## 5.5 modifying the selinux configuration

the main selinux configuration file is:

```bash
/etc/selinux/config
```

open it using:

```bash
sudo vi /etc/selinux/config
```

find the `SELINUX` directive and set it to:

```bash
SELINUX=disabled
```

<br>

### 5.5.1 understanding the available modes

selinux has three main configuration modes.

```bash
SELINUX=enforcing
```

selinux enforces its policies and blocks actions that violate them. this is the normal recommended mode for systems that use selinux.

```bash
SELINUX=permissive
```

selinux does not block policy violations, but it records them for troubleshooting. this is useful when investigating access problems.

```bash
SELINUX=disabled
```

selinux is disabled. on traditional selinux-enabled systems, setting this value in the configuration file takes effect after reboot.

<br>




## 5.6 why a reboot is required

changing `/etc/selinux/config` does not automatically change the current runtime state of selinux.

the configuration file controls the intended state during system startup, while the running kernel maintains the current state.

for example, after changing the configuration to `SELINUX=disabled`, the system might still show selinux as enforcing until it is rebooted.

important: on modern rhel-based systems, fully disabling selinux through the configuration file may require additional steps or kernel boot parameters, depending on the distribution and version. follow the appropriate distribution's documentation before applying this change to a production server.

<br>




## 5.7 troubleshooting an empty configuration file

if `/etc/selinux/config` is empty or missing the required settings, you can recreate its contents using a here document.

```bash
sudo bash -c 'cat > /etc/selinux/config <<EOF
SELINUX=disabled
SELINUXTYPE=targeted
EOF'
```

this command writes the specified configuration into the file.

here, `cat` receives the lines between the two `EOF` markers, `>` redirects the output into the file, and `sudo bash -c` runs the entire command with administrative privileges.

`SELINUXTYPE=targeted` specifies the targeted policy type, which is commonly used on rhel-based systems.

be careful: `>` overwrites the existing file. check the current configuration and back it up before replacing it, especially on production servers.

<br>




## 5.8 checking selinux status

after installing the packages and updating the configuration, check the current state using:

```bash
sestatus
```

example output:

```bash
SELinux status:                 enabled
Current mode:                   enforcing
Mode from config file:          disabled
```

this means selinux is still enabled and enforcing in the running system, but the configuration file specifies that it should be disabled.

after the appropriate reboot and configuration changes, check the status again to confirm the actual result.

<br>




## 5.9 useful selinux commands

check selinux status

```bash
sestatus
```

temporarily switch to permissive mode

```bash
sudo setenforce 0
```

this stops selinux from enforcing policy restrictions at runtime while continuing to record policy violations.

enable enforcing mode again

```bash
sudo setenforce 1
```

this restores runtime enforcement, provided selinux is enabled and the system supports the operation.

restore default file security contexts

```bash
sudo restorecon -Rv /var/www
```

`restorecon` restores the default selinux contexts for files based on the installed policy. `-R` applies the operation recursively, and `-v` displays the changes.

these runtime commands do not replace the persistent settings in `/etc/selinux/config`.

<br>




## 5.10 why selinux matters in devops

selinux helps protect applications and servers by limiting what processes can access, even when traditional file permissions allow it.

for example, if an apache process is compromised, selinux can restrict its access to sensitive files or services outside its permitted scope. this helps limit the potential damage.

understanding selinux is useful when troubleshooting application deployments, web server permissions, container security, and production server hardening.

<br>



## 5.11 real-world scenario: configuring selinux for a custom home directory

in many organizations, linux servers use a separate disk or mount point to store user home directories instead of keeping everything under `/home`.

for example, a rocky linux server might use `/datadisk/home/` to store the home directories of all users. the organization may do this because the separate disk provides more storage, makes capacity management easier, or keeps user data separate from the operating system.

however, when selinux is running in enforcing mode, creating a directory and setting its normal linux permissions may not be enough. **the directory must also have the correct selinux security context.**


<br>


### 5.11.1 understanding the problem

suppose we have a rocky linux server where selinux is enabled and running in enforcing mode. the organization wants all user home directories to be stored under `/datadisk/home/` instead of `/home/`.

first, check the current selinux status:

```bash
sestatus
```

example output:

```bash
SELinux status:                 enabled
Current mode:                   enforcing
```

now, check the user's home directory configuration:

```bash
grep '^james:' /etc/passwd  # this is for system users; there will be no entry for james if he is an ldap user
```

example output:

```bash
james:x:1002:1002::/datadisk/home/james:/bin/bash
```

this entry tells us that the user's home directory is configured as `/datadisk/home/james`.

however, changing the home directory path in `/etc/passwd` does not automatically ensure that the directory exists or that it has the correct selinux context.

depending on how the user was created and how the system is configured, the home directory might not exist yet. for example, `useradd` does not create a home directory unless the appropriate option or system default enables it.



<br>


### 5.11.2 checking normal linux permissions

first, check whether the directory exists:

```bash
ls -ld /datadisk/home
```

if it exists, you can inspect its normal permissions and ownership.

for example:

```bash
drwxr-xr-x. 3 root root 4096 Oct 23 06:00 /datadisk/home
```

these permissions may look perfectly fine. the owner is `root`, the group is `root`, and the directory has read and execute permissions for other users.

but these are only the standard linux permissions. they do not tell us whether selinux considers this directory an appropriate location for user home directories.




<br>


### 5.11.3 checking the selinux context

to inspect the selinux context, run:

```bash
ls -ldZ /datadisk/home
```

the `-Z` option displays the selinux security context along with the file information. (Z stands for "security context".)

a context generally follows this structure:

```bash
user:role:type:level
```

for example:

```bash
system_u:object_r:home_root_t:s0
```

here:

- `system_u` — the selinux user.
- `object_r` — the selinux role for the object.
- `home_root_t` — the selinux type.
- `s0` — the security level.

the **type** is especially important in this example because selinux policies use types to determine which processes can access which resources.

if the directory has an unexpected type, or if its current context does not match the policy expected for that path, it may cause access problems even when the normal linux permissions look correct.

some tools or output formats may show an undefined or unexpected context when a label is missing, unavailable, or not recognized as expected. do not assume the exact problem from that description alone; inspect the actual output and compare it with the expected policy context.




<br>


### 5.11.4 finding the correct selinux context

before changing a context, we should determine which type is appropriate for the directory. we should not guess the type simply because the path is being used for home directories.

for a custom home-directory location, the parent directory that holds individual home directories commonly uses `home_root_t`, while the individual user home directories and their contents can use other types, such as `user_home_dir_t` and `user_home_t`.

we can compare the expected context of the standard `/home` directory with our custom path:

```bash
matchpathcon /home
matchpathcon /datadisk/home
```

`matchpathcon` queries the installed selinux file-context policy to show the expected context for a path. if the second command does not show the expected result, inspect the policy rules directly.

to find the relevant rules for home directories, run:

```bash
sudo semanage fcontext -l | grep -E 'home|datadisk'
```

this lists file-context rules and filters the output for paths containing `home` or `datadisk`.

for example, the installed policy may contain rules similar to these:

```bash
/home                  directory    system_u:object_r:home_root_t:s0
/home/[^/]+            directory    system_u:object_r:user_home_dir_t:s0
/home/[^/]+(/.*)?      all files    system_u:object_r:user_home_t:s0
```

the exact rules can differ by distribution, policy version, and configuration. use the output from your own server as the reference.

this is a useful troubleshooting method for other directories as well. for example, if you need to configure a custom web directory, search for the existing rules associated with `/var/www` and inspect the types used for web content.

```bash
sudo semanage fcontext -l | grep '/var/www'
```

you may find types such as `httpd_sys_content_t` for web content. the correct type depends on what the directory is used for and which service needs to access it.

**the main rule is to identify the intended role of the path first, then find the corresponding type in the installed policy.** do not apply `home_root_t` to unrelated directories just because it works for a particular home-directory scenario.



<br>


### 5.11.5 configuring the custom home-directory path

for a custom home-directory layout such as `/datadisk/home`, a recommended approach is to make the custom path follow the existing `/home` labeling rules.

first, ensure that `/datadisk` exists and is the intended mount point:

```bash
findmnt /datadisk
```

if `/datadisk` is expected to be a separate filesystem, confirm that it is mounted correctly before changing labels.

then configure the custom location to use the same file-context rules as `/home`:

```bash
sudo semanage fcontext -a -t home_root_t '/datadisk'
sudo semanage fcontext -a -e /home /datadisk/home
```

the first command defines the expected type for the top-level `/datadisk` directory as `home_root_t`.

the second command creates a path equivalence rule. it tells selinux to label `/datadisk/home` using the same file-context rules that would apply to `/home`.

this distinction is important: **we are not assigning `home_root_t` to every file and directory under `/datadisk/home`.** instead, we are mapping the custom home-directory path to the standard home-directory policy so individual home directories and their contents can receive their appropriate labels.

the commands above follow the standard selinux approach for home directories stored under a custom top-level directory. verify the resulting rules on your own system before applying them to production. <https://man7.org/linux/man-pages/man8/semanage-fcontext.8.html>




<br>


### 5.11.6 applying the correct contexts with restorecon

adding a rule with `semanage fcontext` defines what the context should be. it does not, by itself, change the context currently stored on the filesystem.

to apply the expected labels, run:

```bash
sudo restorecon -Rv /datadisk
```

here:

- `restorecon` — restores selinux contexts according to the installed policy and local file-context rules.
- `-R` — applies the operation recursively.
- `-v` — displays the changes being made.

we use `/datadisk` so that the top-level directory and the custom home-directory tree are processed. review the output carefully, particularly if the disk contains unrelated application data.

if you only want to process the home-directory tree after confirming that `/datadisk` already has the correct label, you can run:

```bash
sudo restorecon -Rv /datadisk/home
```

remember that `restorecon` applies the contexts defined by the policy and your configured rules. it does not automatically invent the correct type for a directory.



<br>


### 5.11.7 verifying the result

after applying the labels, check the top-level directory:

```bash
ls -ldZ /datadisk
```

then check the custom home-directory path:

```bash
ls -ldZ /datadisk/home
```

if user home directories already exist, inspect them too:

```bash
ls -ldZ /datadisk/home/*
```

you should see contexts appropriate to the different levels of the directory structure. for example, the top-level home-directory root may use `home_root_t`, individual home directories may use `user_home_dir_t`, and their contents may use `user_home_t`.

to verify that the on-disk label matches the expected policy for a particular path, you can also run:

```bash
matchpathcon -V /datadisk/home
```

if a user home directory already exists, verify that path separately as well. remember that `matchpathcon -V` checks the specified path; it does not recursively verify every item beneath it.



<br>


### 5.11.8 troubleshooting if the user still cannot access the home directory

if the context appears correct but the user still cannot log in or access files, check the following:

**check that the home directory exists**

```bash
ls -ld /datadisk/home/james
```

**check the user's configured home directory**

```bash
getent passwd james
```

**check directory ownership and permissions**

```bash
namei -l /datadisk/home/james
```

this helps identify missing execute permissions on any parent directory or incorrect ownership along the path.

**check for selinux denials**

```bash
sudo ausearch -m AVC,USER_AVC -ts recent
```

if the audit tools are installed and audit records are available, this can help identify access denials recorded by selinux.

you can also inspect recent kernel messages:

```bash
sudo journalctl -k --since "15 minutes ago"
```

look for relevant denial messages and confirm whether selinux is actually blocking the operation before changing any additional permissions or policies.


<br>

### 5.11.9 the key takeaway

in production environments, moving user home directories to a separate mount point is a common storage-management decision. but linux permissions and selinux contexts solve two different problems.

`chmod` and `chown` control traditional file access, while selinux applies additional policy-based restrictions. even if a user's directory has the correct ownership and permissions, an incorrect security context can still cause access problems.

the proper solution is to identify the expected context, create a persistent file-context rule with `semanage fcontext`, and apply it using `restorecon`. this keeps the configuration consistent and helps ensure that the correct labels can be restored later.

**use this same approach whenever you move application data, web content, logs, or home directories to a non-standard path: find the intended selinux type first, configure the path mapping, restore the context, and verify the result.**