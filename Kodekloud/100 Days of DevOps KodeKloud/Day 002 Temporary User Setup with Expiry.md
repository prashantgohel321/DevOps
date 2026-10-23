# devops day 02 — creating a temporary linux user with an expiry date

- [devops day 02 — creating a temporary linux user with an expiry date](#devops-day-02--creating-a-temporary-linux-user-with-an-expiry-date)
  - [2.1 real scenario](#21-real-scenario)
  - [2.2 understanding the requirement](#22-understanding-the-requirement)
  - [2.3 creating the temporary user](#23-creating-the-temporary-user)
  - [2.4 verifying the account expiry](#24-verifying-the-account-expiry)
  - [2.5 how linux implements account expiry internally](#25-how-linux-implements-account-expiry-internally)
  - [2.6 account expiry vs password expiry](#26-account-expiry-vs-password-expiry)
  - [2.7 additional commands to explore](#27-additional-commands-to-explore)
  - [2.8 why devops teams use expiring accounts](#28-why-devops-teams-use-expiring-accounts)


## 2.1 real scenario

in production linux environments, not every user needs permanent access. organizations often provide temporary access to developers, contractors, or support engineers for a specific task.

for example, a developer may need server access for one week to troubleshoot an issue. if the account remains active after the work is completed, it becomes a potential security risk.

to prevent this, linux allows administrators to set an account expiry date. once the account expires, normal login access is denied automatically.

in this practical, we will create a user named `anita` on app server 3 and set an expiry date.

<br>



## 2.2 understanding the requirement

we need to ensure three things:

- a linux user named `anita` is created.
- the account can be used during the required access period.
- the account expires automatically on the specified date.

instead of manually disabling the account later, we can configure its expiry when creating the user.

<br>




## 2.3 creating the temporary user

run the following command:

```bash
sudo useradd anita --expiredate 2026-12-01
```

here, `sudo` runs the command with administrative privileges, and `useradd` creates the new linux user.

`anita` is the username. linux assigns the account a numeric uid (user id), which the system uses to identify the user and associate files and processes with that account.

the `--expiredate` option sets the date after which the account expires. the expected format is `YYYY-MM-DD`.

for example, `2026-12-01` means december 1, 2026.

important: account expiry disables normal login access; it does not delete the user or their files. also, a new account's password and authentication settings must be configured appropriately before the user can log in.

<br>




## 2.4 verifying the account expiry

after creating the user, we should verify that the expiry date has been applied correctly.

```bash
sudo chage -l anita
```

`chage` manages user account aging policies, and `-l` lists the current settings without changing them.

example output:

```bash
Last password change                    : never
Password expires                        : never
Password inactive                       : never
Account expires                         : Dec 01, 2026
Minimum number of days between changes  : 0
Maximum number of days between changes  : 99999
```

the exact output may vary between systems. the important line is `Account expires`, which confirms the configured expiry date.

<br>



## 2.5 how linux implements account expiry internally

linux stores local account expiry information in `/etc/shadow`, alongside password hashes and password aging settings. access to this file is restricted because it contains sensitive information.

a simplified entry looks like this:

```bash
anita:$6$hashvalue:19720:0:99999:7::20788:
```

each field is separated by a colon (`:`). the username comes first, followed by the password hash and password aging fields. the account expiry date appears in the eighth field.

linux stores this expiry date as the number of days since january 1, 1970, known as the unix epoch.

when a user attempts to log in, the system's authentication mechanisms check whether the account has expired. if the expiry date has passed, normal login is denied, but the account and its files remain on the system.

<br>



## 2.6 account expiry vs password expiry

these two settings control different things.

account expiry disables normal login access after a specified date. it is commonly used for temporary accounts.

password expiry controls how long a password remains valid. depending on the authentication configuration, the user may be required to change an expired password.

for example:

```bash
sudo chage -M 90 anita
```

here, `-M 90` sets the maximum password age to 90 days. it does not set the account expiry date.

<br>



## 2.7 additional commands to explore

create a user with a home directory and an expiry date

```bash
sudo useradd -m devuser --expiredate 2026-12-01
```

`-m` creates a home directory for the user, while `--expiredate` sets the account expiry date.

change the expiry date of an existing user

```bash
sudo chage -E 2026-12-10 anita
```

`-E` sets a new account expiry date without recreating the user.

remove the account expiry date

```bash
sudo chage -E -1 anita
```

this removes the configured expiry date. however, it does not unlock an account that has been separately locked.

lock the user's password

```bash
sudo usermod -L anita
```

`-L` locks password-based authentication. depending on the system configuration, other authentication methods, such as ssh keys, may still work.

unlock the user's password

```bash
sudo usermod -U anita
```

`-U` unlocks a previously locked password, but it does not remove the account expiry date.

note: these commands manage local linux accounts. ldap accounts are generally managed through the ldap directory or the organization's identity management system.

<br>



## 2.8 why devops teams use expiring accounts

expiring accounts help organizations manage temporary access without relying on administrators to remember when access should end. for example, if a contractor needs access for two weeks, the account can be configured to expire automatically after that period.

this improves security, reduces manual work, and helps organizations enforce access management policies.