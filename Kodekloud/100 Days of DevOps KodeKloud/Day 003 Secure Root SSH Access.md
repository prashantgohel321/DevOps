# devops day 03 — disabling direct root ssh login

- [devops day 03 — disabling direct root ssh login](#devops-day-03--disabling-direct-root-ssh-login)
  - [3.1 real scenario](#31-real-scenario)
  - [3.2 understanding the requirement](#32-understanding-the-requirement)
  - [3.3 how ssh login works internally](#33-how-ssh-login-works-internally)
  - [3.4 editing the ssh configuration](#34-editing-the-ssh-configuration)
    - [3.4.1 configure `PermitRootLogin`](#341-configure-permitrootlogin)
  - [3.5 validating and applying the configuration](#35-validating-and-applying-the-configuration)
    - [3.5.1 reload the ssh service](#351-reload-the-ssh-service)
  - [3.6 understanding the ssh daemon](#36-understanding-the-ssh-daemon)
  - [3.7 why disabling root ssh login is important](#37-why-disabling-root-ssh-login-is-important)
  - [3.8 understanding the `PermitRootLogin` directive](#38-understanding-the-permitrootlogin-directive)
  - [3.9 additional useful commands](#39-additional-useful-commands)
  - [3.10 one important thing: tracing source ip addresses in ssh logs](#310-one-important-thing-tracing-source-ip-addresses-in-ssh-logs)
    - [3.10.1 `iptables` — manage packet filtering rules](#3101-iptables--manage-packet-filtering-rules)
    - [3.10.2 `-t raw` — select the raw table](#3102--t-raw--select-the-raw-table)
    - [3.10.3 `-I PREROUTING` — insert the rule into the prerouting chain](#3103--i-prerouting--insert-the-rule-into-the-prerouting-chain)
    - [3.10.4 `-p tcp` — match tcp packets](#3104--p-tcp--match-tcp-packets)
    - [3.10.5 `--dport 22` — match packets destined for ssh port 22](#3105---dport-22--match-packets-destined-for-ssh-port-22)
    - [3.10.6 `--syn` — identify initial tcp connection requests](#3106---syn--identify-initial-tcp-connection-requests)
    - [3.10.7 `-j LOG` - log matching packets](#3107--j-log---log-matching-packets)
    - [3.10.8 `--log-prefix "SSH-IN: "` - identify the log entries](#3108---log-prefix-ssh-in----identify-the-log-entries)
    - [3.10.9 how to check the logs](#3109-how-to-check-the-logs)
    - [3.10.10 important things to remember](#31010-important-things-to-remember)


## 3.1 real scenario

in production environments, administrators use ssh (secure shell) to connect to linux servers remotely. however, ssh is also a common target for attackers who try to gain access by guessing usernames and passwords.

the `root` account is especially important because it has unrestricted privileges on the system. allowing direct root login increases the risk of unauthorized access.

to improve security, administrators disable direct root login through ssh and instead log in using their personal accounts before using `sudo` for administrative tasks.

in this practical, we will disable direct root ssh login across the application servers.

<br>



## 3.2 understanding the requirement

the security team wants us to:

- prevent users from logging in through ssh using the `root` account.
- apply the configuration across all application servers.
- allow administrators to perform privileged tasks through `sudo`.

this reduces the risk of attackers targeting the root account directly and improves accountability because administrative actions can be associated with individual user accounts.

<br>



## 3.3 how ssh login works internally

when someone connects to a linux server using ssh, the following steps take place:

1. the ssh client sends a connection request to the server.
2. the ssh daemon (`sshd`) receives the request.
3. the daemon checks its configuration, including the rules in `/etc/ssh/sshd_config`.
4. authentication takes place according to the configured rules.
5. if authentication succeeds and access is permitted, the user gets a session.

this is why we can control direct root login through the ssh server configuration.

<br>



## 3.4 editing the ssh configuration

the ssh server configuration is usually stored in:

```bash
/etc/ssh/sshd_config
```

open the file using:

```bash
sudo vi /etc/ssh/sshd_config
```

here, `sudo` provides administrative privileges, `vi` is the text editor, and `/etc/ssh/sshd_config` is the file we need to modify.

<br>



### 3.4.1 configure `PermitRootLogin`

find the following directive:

```bash
#PermitRootLogin yes
```

the `#` symbol means the line is commented out, so it is not an active setting.

change it to:

```bash
PermitRootLogin no
```

this tells the ssh daemon to reject direct ssh login attempts using the root account.

important: check for duplicate directives or configuration files included through `Include` statements. the effective setting depends on how ssh configuration is processed, so verify it rather than assuming that changing one line always determines the final value.

<br>



## 3.5 validating and applying the configuration

before applying the change, test the configuration for syntax errors.

```bash
sudo sshd -t
```

if the command returns no output, the configuration has passed the syntax check.

### 3.5.1 reload the ssh service

after validating the configuration, apply the changes:

```bash
sudo systemctl reload sshd
```

`systemctl` manages services on systems using systemd, while `reload` asks the service to reload its configuration without performing a full restart.

on some distributions, the service is named `ssh` instead of `sshd`. use the service name appropriate for your system.

practical tip: keep your current ssh session open and test a second connection using your normal administrator account before closing it. this helps prevent accidental lockout.

<br>




## 3.6 understanding the ssh daemon

the ssh server process is called `sshd`. the letter `d` stands for daemon, which is a background process that waits for requests and provides a service.

other examples include:

- `sshd` — ssh server.
- `httpd` — apache web server on many distributions.
- `dockerd` — docker engine.

these services commonly run in the background and can be managed using `systemctl`.

<br>



## 3.7 why disabling root ssh login is important

protection against brute-force attacks: automated bots often try common usernames such as `root`. disabling direct root login removes this direct login path.

better accountability: administrators connect using their own accounts and use `sudo` for privileged commands. this makes it easier to identify who performed administrative actions.

for example, a sudo log entry may look like this:

```bash
prashant : TTY=pts/0 ; PWD=/home/prashant ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx
```

to search for sudo activity on ubuntu or debian:

```bash
sudo grep sudo /var/log/auth.log
```

on rhel-based systems, such as rocky linux:

```bash
sudo grep sudo /var/log/secure
```

these log file locations depend on the distribution and logging configuration.

reduced risk of accidental damage: working directly as root means every command runs with full privileges. using `sudo` encourages administrators to elevate privileges only when needed, although dangerous commands can still be run through `sudo`.

<br>



## 3.8 understanding the `PermitRootLogin` directive

the `PermitRootLogin` directive controls whether root can log in through ssh.

| setting             | behavior                                                                                             |
| ------------------- | ---------------------------------------------------------------------------------------------------- |
| `yes`               | permits root ssh login, subject to other authentication settings.                                    |
| `no`                | blocks root login through ssh.                                                                       |
| `prohibit-password` | blocks password-based root login but allows supported non-password methods, such as ssh public keys. |

for most production servers, `PermitRootLogin no` is a good security baseline when administrators have another working way to access the server and elevate privileges.

<br>




## 3.9 additional useful commands

check the ssh service status

```bash
sudo systemctl status sshd
```

reload the ssh configuration

```bash
sudo systemctl reload sshd
```

check the configuration for syntax errors

```bash
sudo sshd -t
```

view ssh service logs

```bash
sudo journalctl -u sshd
```

to follow the logs in real time:

```bash
sudo journalctl -u sshd -f
```

here, `-u` filters logs for the specified service, while `-f` continuously displays new log entries as they arrive.

<br>




## 3.10 one important thing: tracing source ip addresses in ssh logs

when monitoring ssh logs, we often need to know which ip address is trying to connect to our linux server. this is useful when investigating failed login attempts, checking suspicious connections, or identifying systems that are trying to access the server without authorization.

for example, imagine you have a linux server that allows ssh connections on port `22`. if someone tries to connect from the ip address `192.168.1.50`, you may want to identify that source ip in your system logs.

we can use `iptables` to log incoming ssh connection attempts with the following command:

```bash
sudo iptables -t raw -I PREROUTING -p tcp --dport 22 --syn -j LOG --log-prefix "SSH-IN: "
```

let's understand how this command works, step by step.


<br>



### 3.10.1 `iptables` — manage packet filtering rules

`iptables` is a linux utility used to configure rules that control how network packets are handled. it can filter traffic, perform network address translation (nat), and log matching packets.

in this example, we are not blocking ssh connections. we are simply adding a logging rule to record matching incoming packets.


<br>



### 3.10.2 `-t raw` — select the raw table

the `-t` option specifies which iptables table to use. here, `raw` selects the raw table.

iptables has different tables for different networking purposes. for example, the `filter` table is commonly used to allow or block traffic, while the `nat` table handles network address translation.

the raw table is mainly used for special packet-handling operations before normal connection tracking. it also supports logging rules.


<br>



### 3.10.3 `-I PREROUTING` — insert the rule into the prerouting chain

the `-I` option inserts a rule into a chain. `PREROUTING` is a chain in the raw table that processes incoming packets before the kernel makes its normal routing decision. A kernel routing decision is the process by which the Linux kernel determines where a packet should go, such as whether it should be delivered to the local server or forwarded to another network.

For example, when a packet arrives at the server's network interface, it passes through the PREROUTING stage before Linux decides whether the packet is intended for the local server or needs to be forwarded to another destination.

Inserting the rule here allows us to inspect matching incoming packets early in the networking process, before the kernel makes its routing decision. This is useful when we need to process or modify incoming packets before Linux determines their destination.


<br>


### 3.10.4 `-p tcp` — match tcp packets

the `-p` option specifies the network protocol to match. here, `tcp` means that the rule applies only to tcp packets.

ssh normally uses tcp to establish a reliable connection between the client and the server. therefore, this condition helps us focus on tcp traffic rather than other protocols such as udp.


<br>


### 3.10.5 `--dport 22` — match packets destined for ssh port 22

the `--dport` option specifies the destination port of the packet.

```bash
--dport 22
```

ssh servers commonly listen on tcp port `22`. this condition matches packets whose destination port is `22`.

for example, if a client at `192.168.1.50` sends a tcp connection request to your server's port `22`, the packet matches this condition, assuming the server is using the standard ssh port.

if your ssh service listens on a different port, you must adjust this value accordingly.


<br>


### 3.10.6 `--syn` — identify initial tcp connection requests

tcp establishes a connection through a process called the tcp three-way handshake. the client first sends a packet with the `syn` flag set, the server responds with `syn-ack`, and the client completes the handshake with `ack`.

the `--syn` option matches tcp packets with the syn flag set and the ack, rst, and fin flags unset. this is commonly used to identify initial tcp connection attempts.

for example, when a client tries to establish a new ssh connection, its initial tcp packet normally matches this condition.

however, remember that a tcp connection attempt is not the same as an ssh login attempt. this rule logs the initial network connection request; it does not tell you whether the user entered a password, whether authentication succeeded, or whether the connection was malicious.


<br>


### 3.10.7 `-j LOG` - log matching packets

the `-j` option specifies what action iptables should perform when a packet matches the rule.

here, `LOG` tells the kernel to write a log entry for the matching packet.

this is a logging action, not a blocking action. the packet continues through the normal networking rules after being logged, so this command does not automatically prevent ssh connections.


<br>


### 3.10.8 `--log-prefix "SSH-IN: "` - identify the log entries

the `--log-prefix` option adds a custom text prefix to each log entry generated by this rule.

```bash
--log-prefix "SSH-IN: "
```

we use `SSH-IN:` so that these entries are easier to identify when searching through system logs.

for example, a log entry may contain information similar to this:

```bash
SSH-IN: IN=eth0 SRC=192.168.1.50 DST=192.168.1.100 PROTO=TCP SPT=51432 DPT=22
```

the exact output depends on your system and kernel logging configuration. in this example:

- `IN=eth0` — the network interface on which the packet arrived.
- `SRC=192.168.1.50` — the source ip address of the packet.
- `DST=192.168.1.100` — the destination ip address, belonging to the server.
- `PROTO=TCP` — the packet uses the tcp protocol.
- `SPT=51432` — the source port used by the client.
- `DPT=22` — the destination port on the server, commonly used by ssh.

the most important fields for tracing the connection are `SRC` and `DST`. the source address tells you where the packet appears to have originated, while the destination address tells you which server address it was sent to.


<br>


### 3.10.9 how to check the logs

on many linux systems, kernel messages are available through `journalctl`:

```bash
sudo journalctl -k
```

to search specifically for the prefix we configured, run:

```bash
sudo journalctl -k | grep 'SSH-IN:'
```

if the kernel messages are also written to a traditional log file, you may find them in `/var/log/syslog` or `/var/log/messages`, depending on the distribution and logging configuration.

if no entries appear, check whether the rule is installed, whether incoming packets match its conditions, and whether kernel logging is configured correctly.


<br>


### 3.10.10 important things to remember

this rule records initial incoming tcp connection requests to port 22, not complete ssh login activity. it does not confirm whether a user successfully authenticated or whether an attacker gained access.

also, because the rule is inserted into the raw table, it runs early in packet processing. the `LOG` target can generate many messages if a server receives a high volume of connection attempts, so monitor log volume on production systems.

finally, the rule changes the live iptables configuration and may not survive a reboot unless your system has a mechanism to persist firewall rules. if the server uses `nftables`, `firewalld`, or another firewall manager, check the existing configuration before making changes.

in simple words: this command helps you identify the source ip addresses of incoming ssh connection requests by recording matching packets in the kernel logs. to investigate actual login failures or successful logins, combine these records with ssh authentication logs, such as those available through `journalctl -u ssh` or `journalctl -u sshd`, depending on your distribution.