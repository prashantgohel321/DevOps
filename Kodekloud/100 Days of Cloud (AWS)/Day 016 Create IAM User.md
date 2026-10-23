# cloud (aws) day 16 — creating an iam user

- [cloud (aws) day 16 — creating an iam user](#cloud-aws-day-16--creating-an-iam-user)
  - [16.1 real scenario](#161-real-scenario)
  - [16.2 understanding the requirement](#162-understanding-the-requirement)
  - [16.3 method 1 — using the aws management console](#163-method-1--using-the-aws-management-console)
    - [16.3.1 open iam](#1631-open-iam)
    - [16.3.2 enter the user details](#1632-enter-the-user-details)
    - [16.3.3 configure permissions](#1633-configure-permissions)
    - [16.3.4 verify the user](#1634-verify-the-user)
  - [16.4 method 2 — using the aws cli](#164-method-2--using-the-aws-cli)
    - [16.4.1 create the iam user](#1641-create-the-iam-user)
    - [16.4.2 verify the user](#1642-verify-the-user)
  - [16.5 understanding why iam is a global service](#165-understanding-why-iam-is-a-global-service)
  - [16.6 additional aws iam practice notes — users, groups, policies, roles, and access keys](#166-additional-aws-iam-practice-notes--users-groups-policies-roles-and-access-keys)
    - [16.6.1 understanding the main iam resources](#1661-understanding-the-main-iam-resources)
    - [16.6.2 preparing the aws cli environment](#1662-preparing-the-aws-cli-environment)
    - [16.6.3 iam user management](#1663-iam-user-management)
      - [create a user](#create-a-user)
      - [get a specific user](#get-a-specific-user)
      - [list all users](#list-all-users)
      - [update a username or path](#update-a-username-or-path)
      - [delete a user](#delete-a-user)
    - [16.6.4 iam group management](#1664-iam-group-management)
      - [create a group](#create-a-group)
      - [get a group and its members](#get-a-group-and-its-members)
      - [list all groups](#list-all-groups)
      - [add a user to a group](#add-a-user-to-a-group)
      - [check which groups a user belongs to](#check-which-groups-a-user-belongs-to)
      - [remove a user from a group](#remove-a-user-from-a-group)
      - [delete a group](#delete-a-group)
    - [16.6.5 managed policy management](#1665-managed-policy-management)
      - [list managed policies](#list-managed-policies)
      - [find a policy by name](#find-a-policy-by-name)
      - [get policy details](#get-policy-details)
      - [create a customer-managed policy](#create-a-customer-managed-policy)
      - [delete a customer-managed policy](#delete-a-customer-managed-policy)
    - [16.6.6 attaching and detaching policies](#1666-attaching-and-detaching-policies)
      - [attach a policy to a user](#attach-a-policy-to-a-user)
      - [attach a policy to a group](#attach-a-policy-to-a-group)
      - [attach a policy to a role](#attach-a-policy-to-a-role)
    - [16.6.7 inline policy management](#1667-inline-policy-management)
      - [add an inline policy to a user](#add-an-inline-policy-to-a-user)
      - [list a user's inline policies](#list-a-users-inline-policies)
      - [retrieve a specific inline policy](#retrieve-a-specific-inline-policy)
      - [delete an inline policy from a user](#delete-an-inline-policy-from-a-user)
    - [16.6.8 iam role management](#1668-iam-role-management)
      - [create a trust policy](#create-a-trust-policy)
      - [create a role](#create-a-role)
      - [get role details](#get-role-details)
      - [list roles](#list-roles)
      - [attach a permissions policy to the role](#attach-a-permissions-policy-to-the-role)
      - [list the role's attached policies](#list-the-roles-attached-policies)
      - [list the role's inline policies](#list-the-roles-inline-policies)
      - [update a role's trust policy](#update-a-roles-trust-policy)
      - [delete a role](#delete-a-role)
    - [16.6.9 iam console passwords and login profiles](#1669-iam-console-passwords-and-login-profiles)
      - [create a login profile](#create-a-login-profile)
      - [get a login profile](#get-a-login-profile)
      - [update a user's password as an administrator](#update-a-users-password-as-an-administrator)
      - [change your own password](#change-your-own-password)
      - [delete a login profile](#delete-a-login-profile)
    - [16.6.10 iam access key management](#16610-iam-access-key-management)
      - [create an access key](#create-an-access-key)
      - [list access keys for a user](#list-access-keys-for-a-user)
      - [check a specific access key's last-used information](#check-a-specific-access-keys-last-used-information)
      - [deactivate an access key](#deactivate-an-access-key)
      - [reactivate an access key](#reactivate-an-access-key)
      - [delete an access key](#delete-an-access-key)
    - [16.6.11 aws account alias management](#16611-aws-account-alias-management)
      - [create an account alias](#create-an-account-alias)
      - [list account aliases](#list-account-aliases)
      - [delete an account alias](#delete-an-account-alias)
    - [16.6.12 quick reference — create, get, list, and delete commands](#16612-quick-reference--create-get-list-and-delete-commands)
    - [16.6.13 important troubleshooting and safety notes](#16613-important-troubleshooting-and-safety-notes)


## 16.1 real scenario

in aws, we use iam (identity and access management) to control who can access our aws account and what actions they are allowed to perform.

for example, if a new developer joins a project, we may need to create an iam user for them. we can then assign the required permissions based on their responsibilities.

in this practical, we will create an iam user named `iamuser_ammar`.

<br>



## 16.2 understanding the requirement

the task is simple:

- create an iam user named `iamuser_ammar`.
- do not attach any additional permissions or policies unless required.
- verify that the user has been created successfully.

important: creating an iam user does not automatically give them access to aws resources. their access depends on the permissions assigned to them.

<br>



## 16.3 method 1 — using the aws management console

### 16.3.1 open iam

log in to the aws management console using provided credentials. search for `iam` in the top search bar and open the iam service.

in the left navigation pane, select users, then click create user.

<br>



### 16.3.2 enter the user details

enter the username:

```bash
iamuser_ammar
```

if the task only requires creating the iam user, leave the option for aws management console access unchecked. click next.

<br>



### 16.3.3 configure permissions

since this task only requires creating the user, you can skip attaching policies or adding the user to a group.

review the username and click create user.

<br>



### 16.3.4 verify the user

return to the iam users list and check that `iamuser_ammar` appears.

this confirms that the user has been created.

<br>
<br>



## 16.4 method 2 — using the aws cli

you can also create the user directly from a terminal where the aws cli is configured with appropriate permissions.

### 16.4.1 create the iam user

run:

```bash
aws iam create-user --user-name iamuser_ammar
```

here, `aws iam` specifies the iam service, `create-user` creates a new user, and `--user-name` specifies the username.

because iam is a global service, you do not normally need to specify a region for this command.

<br>



### 16.4.2 verify the user

run:

```bash
aws iam get-user --user-name iamuser_ammar
```


example output:

```bash
{
    "User": {
        "Path": "/",
        "UserName": "iamuser_ammar",
        "UserId": "AIDA2AQ43XUV23M4UMTTO",
        "Arn": "arn:aws:iam::688329047339:user/iamuser_ammar",
        "CreateDate": "2026-10-23T23:04:56Z"
    }
}
```

the values above are illustrative. your actual output will contain the user's real id, account number, and creation timestamp.

the important fields are:

- `UserName` — the iam username.
- `UserId` — the unique identifier assigned to the user.
- `Arn` — the amazon resource name used to identify the user in aws.
- `CreateDate` — the date and time the user was created.

if the command returns the user details successfully, the user exists in your aws account.

another way to verify is to list all users:

```bash
aws iam list-users
```

example output:

```bash
{
    "Users": [
        {
            "Path": "/",
            "UserName": "iamuser_ammar",
            "UserId": "AIDA2AQ43XUV23M4UMTTO",
            "Arn": "arn:aws:iam::688329047339:user/iamuser_ammar",
            "CreateDate": "2026-10-23T23:04:56Z"
        },
        {
            "Path": "/",
            "UserName": "kk_labs_user_699929",
            "UserId": "AIDA2AQ43XUV66PEU6XVX",
            "Arn": "arn:aws:iam::688329047339:user/kk_labs_user_699929",
            "CreateDate": "2026-10-23T10:32:33Z"
        }
    ]
}
```

<br>



## 16.5 understanding why iam is a global service

unlike services such as ec2, vpc, and ebs, which generally use region-specific resources, **iam is a global service**.

this means an iam user created in your aws account can be used for access across regions, subject to the permissions and resource restrictions configured for that user.

for example, if you create `iamuser_ammar`, you do not need to create a separate iam user for `us-east-1` and another for `ap-south-1`.

the same iam identity applies across your aws account. that is why the iam console does not have the usual region selector.

---

<br>
<br>




## 16.6 additional aws iam practice notes — users, groups, policies, roles, and access keys

these notes are separate from the original task of creating an iam user. the goal here is to build practical experience with aws iam through the aws cli, covering how to create, view, list, update, attach, detach, and delete iam resources.

in a real devops environment, you will often need to create a user, assign permissions through a group, allow an application to assume a role, reset a console password, or rotate access keys. understanding these operations helps you manage iam without depending entirely on the aws management console.

before starting: use a personal aws lab account or a dedicated sandbox account. some commands below change permissions or permanently delete resources. run the `get` and `list` commands first, verify what you are changing, and only then perform the write or delete operation.

<br>



### 16.6.1 understanding the main iam resources

| resource      | purpose                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------ |
| user          | represents an iam identity, traditionally used by a person or application requiring long-term credentials    |
| group         | groups iam users so permissions can be managed together                                                      |
| policy        | a json document that defines which aws actions are allowed or denied                                         |
| role          | an identity that trusted users, aws services, or other principals can assume to obtain temporary credentials |
| login profile | stores an iam user's console-password configuration                                                          |
| access key    | provides long-term programmatic credentials for an iam user                                                  |
| account alias | provides a friendly name for the aws account's sign-in url                                                   |

there are two important ways to assign policies. an attached policy is a separate managed policy linked to a user, group, or role. an inline policy is embedded directly into that specific user, group, or role.

for example, if five developers need the same read-only permissions, attaching one managed policy to their group is usually easier to maintain than creating five separate inline policies.


<br>



### 16.6.2 preparing the aws cli environment

before practising iam commands, verify that the aws cli is installed and that your credentials are configured.

```bash
aws --version
aws sts get-caller-identity
```

`aws sts get-caller-identity` shows the aws account and identity associated with the current credentials. this helps you confirm that you are working in the intended account before creating or deleting resources.

you can check the configured cli profile using:

```bash
aws configure list
aws configure list-profiles
```

if you use a named profile, add `--profile dev-lab` to your commands, replacing `dev-lab` with your actual profile name.

for example:

```bash
aws iam list-users --profile dev-lab
```

iam is a global service, so the commands below generally do not require a `--region` option.

the commands follow the standard aws cli iam command structure. you can also use the [official aws iam cli reference](https://docs.aws.amazon.com/cli/latest/reference/iam/) to explore each operation and its available parameters.

<br>


### 16.6.3 iam user management

an iam user represents an identity in your aws account. you can create users, inspect their details, list users, update their properties, and delete them when they are no longer required.

for the examples below, we will use this username:

```bash
USER_NAME="iamuser_ammar"
```

#### create a user

```bash
aws iam create-user --user-name "$USER_NAME"
```

this creates the iam user but does not automatically give it permissions, a console password, or access keys.

#### get a specific user

```bash
aws iam get-user --user-name "$USER_NAME"
```

this returns the user's details, including the username, user id, arn, path, and creation date.

#### list all users

```bash
aws iam list-users
```

to display only the usernames:

```bash
aws iam list-users --query 'Users[*].UserName' --output table
```


`--query` filters the json response using jmespath, while `--output table` displays the result in a readable table.


#### update a username or path

```bash
aws iam update-user --user-name "$USER_NAME" --new-user-name "ammar-dev"
```

this renames the user. the optional `--new-path` parameter can be used to change the user's path instead.

what is path? an iam path is a way to organize users, groups, and roles in a hierarchical structure. it is primarily for administrative convenience and does not affect permissions.

it is used in the arn of the user. for example, a user with path `/developers/` and username `iamuser_ammar` has the arn:

```bash
arn:aws:iam::account-id:user/developers/iamuser_ammar
```

purpose: paths can help organize users by department, project, or role. for example, you might have `/developers/`, `/admins/`, and `/interns/` as paths to group users logically.


#### delete a user

```bash
aws iam delete-user --user-name "$USER_NAME"
```

deletion can fail if the user still has access keys, a console login profile, attached policies, inline policies, group memberships, or other associated resources. clean up those dependencies first.

important: deleting a user is not the same as disabling access temporarily. for a user who may be needed again, consider deactivating access keys and removing or restricting permissions before deciding to delete the account.

so the actual steps to delete a user safely are:

```bash

# 1. list and delete access keys
aws iam list-access-keys --user-name "$USER_NAME"

# 2. delete each access key
aws iam delete-access-key --user-name "$USER_NAME" --access-key-id "AKIAEXAMPLEKEYID"

# 3. delete or the login profile if it exists
aws iam delete-login-profile --user-name "$USER_NAME"

# 4. detach any attached managed policies
aws iam list-attached-user-policies --user-name "$USER_NAME"
aws iam detach-user-policy --user-name "$USER_NAME" --policy-arn "arn:aws:iam::aws:policy/ReadOnlyAccess"

# 5. delete any inline policies
aws iam list-user-policies --user-name "$USER_NAME"
aws iam delete-user-policy --user-name "$USER_NAME" --policy-name "InlinePolicyName"

# 6. remove the user from any groups
aws iam list-groups-for-user --user-name "$USER_NAME"
aws iam remove-user-from-group --user-name "$USER_NAME" --group-name "$GROUP_NAME"

# 7. finally, delete the user
aws iam delete-user --user-name "$USER_NAME"

```

<br>



### 16.6.4 iam group management

groups make permission management easier. instead of attaching the same policy to every developer, you can attach it to a group and add the required users to that group.

for example, imagine you have a group named `developers` and several developers who need the same permissions.

```bash
GROUP_NAME="developers"
```

#### create a group

```bash
aws iam create-group --group-name "$GROUP_NAME"
```

#### get a group and its members

```bash
aws iam get-group --group-name "$GROUP_NAME"
```

this returns the group details and its members. the response can be paginated if there are many users.

#### list all groups

```bash
aws iam list-groups
```

to display just the group names:

```bash
aws iam list-groups --query 'Groups[*].GroupName' --output table
```

#### add a user to a group

```bash
aws iam add-user-to-group --user-name "$USER_NAME" --group-name "$GROUP_NAME"
```

the user receives the permissions granted through the group's policies, subject to other applicable policies and restrictions.

#### check which groups a user belongs to

```bash
aws iam list-groups-for-user --user-name "$USER_NAME"
```

#### remove a user from a group

```bash
aws iam remove-user-from-group --user-name "$USER_NAME" --group-name "$GROUP_NAME"
```

this removes the group membership, so the user no longer receives permissions through that group. the user may still have permissions from directly attached policies, other groups, or other applicable authorization mechanisms.

#### delete a group

```bash
aws iam delete-group --group-name "$GROUP_NAME"
```

before deleting the group, remove its users, detach its managed policies, and delete its inline policies.

<br>



### 16.6.5 managed policy management

a managed policy is a separate json permissions document that can be attached to users, groups, or roles.

for example, aws provides a managed policy called `ReadOnlyAccess`. it grants read-only access across many aws services, subject to the policy's actual contents and any other applicable restrictions.

we will use the following policy arn in our examples:

```bash
POLICY_ARN="arn:aws:iam::aws:policy/ReadOnlyAccess"
```

#### list managed policies

```bash
aws iam list-policies
```

by default, this lists customer-managed and aws-managed policies in the account's policy inventory, with pagination as needed. to list only aws-managed policies:

```bash
aws iam list-policies --scope AWS
```

to list policies created in your account:

```bash
aws iam list-policies --scope Local
```

#### find a policy by name

```bash
aws iam list-policies --scope AWS --query 'Policies[?PolicyName==`ReadOnlyAccess`].[PolicyName,Arn]' --output table
```

#### get policy details

```bash
aws iam get-policy --policy-arn "$POLICY_ARN"
```

this returns metadata such as the policy arn, default version id, creation date, and attachment count.

to inspect the actual permissions in the policy, retrieve its default version:

```bash
aws iam get-policy-version --policy-arn "$POLICY_ARN" --version-id v1
```

the version id above is only an example. use the `DefaultVersionId` returned by `get-policy` rather than assuming that every policy uses `v1`.

#### create a customer-managed policy

first, create a file named `readonly-s3-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow", // supported values are "Allow" or "Deny"
      "Action": [ // this section defines the aws actions that are allowed or denied
        "s3:ListAllMyBuckets", // this are the aws managed actions for s3. full list in the aws documentation.
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": "*" // this specifies the resources the policy applies to. "*" means all resources, but in production, you should scope this to specific resource arns.
    }
  ]
}
```

then create the policy:

```bash
aws iam create-policy --policy-name "LabS3ReadOnlyPolicy" --policy-document file://readonly-s3-policy.json
```

this creates a customer-managed policy. the json above is an illustrative practice policy, not a recommendation to grant these actions across all resources in production. for production, scope the resource arns appropriately and verify the required permissions.

#### delete a customer-managed policy

```bash
aws iam list-policies --scope Local --query 'Policies[?PolicyName==`LabS3ReadOnlyPolicy`].[PolicyName,Arn]' --output table
aws iam delete-policy --policy-arn "$POLICY_ARN"
```

this operation deletes a customer-managed policy only when its dependencies have been removed. you cannot delete an aws-managed policy owned by aws.

before deleting a customer-managed policy, detach it from all users, groups, and roles, and delete its non-default versions. the default version cannot be deleted separately; deleting the policy removes the policy itself.

<br>

### 16.6.6 attaching and detaching policies

this is one of the most important iam operations to practise. creating a policy does not automatically grant its permissions to a user, group, or role. you must attach the policy to the intended identity.

#### attach a policy to a user

```bash
aws iam attach-user-policy --user-name "$USER_NAME" --policy-arn "$POLICY_ARN"
```

to verify the attached policies:

```bash
aws iam list-attached-user-policies --user-name "$USER_NAME"
```

to detach a policy:

```bash
aws iam detach-user-policy --user-name "$USER_NAME" --policy-arn "$POLICY_ARN"
```

#### attach a policy to a group

```bash
aws iam attach-group-policy --group-name "$GROUP_NAME" --policy-arn "$POLICY_ARN"
```

list the group's attached policies:

```bash
aws iam list-attached-group-policies --group-name "$GROUP_NAME"
```

detach a policy from the group:

```bash
aws iam detach-group-policy --group-name "$GROUP_NAME" --policy-arn "$POLICY_ARN"
```

#### attach a policy to a role

```bash
aws iam attach-role-policy --role-name "DevOpsRole" --policy-arn "$POLICY_ARN"
```

list attached role policies:

```bash
aws iam list-attached-role-policies --role-name "DevOpsRole"
```

detach a policy from the role:

```bash
aws iam detach-role-policy --role-name "DevOpsRole" --policy-arn "$POLICY_ARN"
```

the distinction is simple: `attach-user-policy`, `attach-group-policy`, and `attach-role-policy` attach managed policies to different types of iam identities. their matching `detach-*` commands remove those attachments.

<br>


### 16.6.7 inline policy management

an inline policy is a permissions document embedded directly into one user, group, or role. unlike a managed policy, it is not a standalone policy that you can attach to multiple identities.

we will use an inline policy to practise granting a user permission to list s3 buckets.

create a file named `user-s3-inline-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    }
  ]
}
```

#### add an inline policy to a user

```bash
aws iam put-user-policy --user-name "$USER_NAME" --policy-name "ListS3Buckets" --policy-document file://user-s3-inline-policy.json
```

`put-user-policy` creates a new inline policy or replaces the existing inline policy if the same policy name already exists on that user.

#### list a user's inline policies

```bash
aws iam list-user-policies --user-name "$USER_NAME"
```

#### retrieve a specific inline policy

```bash
aws iam get-user-policy --user-name "$USER_NAME" --policy-name "ListS3Buckets"
```

#### delete an inline policy from a user

```bash
aws iam delete-user-policy --user-name "$USER_NAME" --policy-name "ListS3Buckets"
```

notice the difference: `delete-user-policy` deletes an inline policy, whereas `detach-user-policy` removes an attachment to a managed policy.

the equivalent commands for groups and roles follow the same pattern:

| operation            | group                 | role                 |
| -------------------- | --------------------- | -------------------- |
| create or replace    | `put-group-policy`    | `put-role-policy`    |
| list inline policies | `list-group-policies` | `list-role-policies` |
| retrieve a policy    | `get-group-policy`    | `get-role-policy`    |
| delete a policy      | `delete-group-policy` | `delete-role-policy` |

for example, to inspect inline policies attached to a role:

```bash
aws iam list-role-policies --role-name "DevOpsRole"
```

to retrieve one:

```bash
aws iam get-role-policy --role-name "DevOpsRole" --policy-name "S3ReadInline"
```

to delete it:

```bash
aws iam delete-role-policy --role-name "DevOpsRole" --policy-name "S3ReadInline"
```

### 16.6.8 iam role management

an iam role is different from an iam user. a role is an identity that a trusted principal can assume to obtain temporary credentials.

for example, an ec2 instance may need to read objects from s3. instead of storing long-term access keys on the instance, we can assign an appropriate iam role through an instance profile.

a role has two separate permission-related components:

- trust policy: defines who or what is allowed to assume the role.
- permissions policy: defines which aws actions the role can perform after it is assumed.

creating a role with only a trust policy does not automatically give it permission to read s3 objects.

#### create a trust policy

create a file named `trust-policy.json` for an ec2 role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

this trust policy allows the ec2 service to assume the role. it does not grant the role any s3 permissions by itself.

#### create a role

```bash
aws iam create-role --role-name "DevOpsRole" --assume-role-policy-document file://trust-policy.json
```

#### get role details

```bash
aws iam get-role --role-name "DevOpsRole"
```

this returns the role's metadata and its trust policy.

#### list roles

```bash
aws iam list-roles
```

to display only role names:

```bash
aws iam list-roles --query 'Roles[*].RoleName' --output table
```

#### attach a permissions policy to the role

for a lab demonstration, we can attach the aws-managed `ReadOnlyAccess` policy:

```bash
aws iam attach-role-policy --role-name "DevOpsRole" --policy-arn "arn:aws:iam::aws:policy/ReadOnlyAccess"
```

this is a broad read-only policy for demonstration purposes. in production, prefer a policy limited to the specific services and resources the application requires.

#### list the role's attached policies

```bash
aws iam list-attached-role-policies --role-name "DevOpsRole"
```

#### list the role's inline policies

```bash
aws iam list-role-policies --role-name "DevOpsRole"
```

#### update a role's trust policy

if the trusted principal changes, you can update the trust relationship using:

```bash
aws iam update-assume-role-policy --role-name "DevOpsRole" --policy-document file://trust-policy.json
```

be careful: this replaces the role's existing trust policy document. review the current policy first so that you do not unintentionally remove required trusted principals.

#### delete a role

```bash
aws iam delete-role --role-name "DevOpsRole"
```

before deletion, detach its managed policies, delete its inline policies, and remove it from any instance profiles. if the role is being used by a running workload, check those dependencies before removing it.

practical example: if an ec2 application needs s3 access, you create a role, configure the trust policy for ec2, attach a narrowly scoped s3 permissions policy, and assign the role to the instance through an instance profile. the application can then obtain temporary credentials rather than relying on permanent access keys.

<br>



### 16.6.9 iam console passwords and login profiles

an iam user can exist without having a console password. a login profile is the configuration that enables password-based console access for an iam user.

there are three operations worth distinguishing: creating the initial password, changing an existing password as an administrator, and allowing a user to change their own password.

#### create a login profile

```bash
aws iam create-login-profile --user-name "$USER_NAME" --password-reset-required
```

the command above illustrates the option for requiring a password reset, but it is incomplete because `--password` is a required parameter. a complete example is:

```bash
aws iam create-login-profile --user-name "$USER_NAME" --password 'replace-with-a-lab-password' --password-reset-required
```

use a strong, unique password that satisfies the account's password policy. avoid placing real passwords directly in shell commands because they can be exposed through shell history or process information. for safer practice, use a protected json input file or another secure credential-handling method.

#### get a login profile

```bash
aws iam get-login-profile --user-name "$USER_NAME"
```

this checks whether the user has a login profile. it does not return the actual password.

#### update a user's password as an administrator

```bash
aws iam update-login-profile --user-name "$USER_NAME" --password 'replace-with-a-new-lab-password' --password-reset-required
```

this changes the existing console password and requires the user to reset it at the next sign-in.

#### change your own password

```bash
aws iam change-password --old-password 'your-current-password' --new-password 'your-new-password'
```

`change-password` is intended for the currently authenticated iam user changing their own password. it is not the command an administrator uses to reset another user's password.

#### delete a login profile

```bash
aws iam delete-login-profile --user-name "$USER_NAME"
```

this removes the user's console-password profile. it does not delete the iam user or automatically delete the user's access keys.

remember: console access and programmatic access are separate. removing a login profile does not automatically disable access through existing access keys.

<br>



### 16.6.10 iam access key management

access keys are used for programmatic access to aws through the cli, sdk, or other applications. an access key consists of an access key id and a secret access key.

for example, an application might use credentials to call an aws api. however, for applications running on ec2, an iam role with temporary credentials is generally preferred over storing long-term iam user keys.

#### create an access key

```bash
aws iam create-access-key --user-name "$USER_NAME"
```

the response contains the access key id and secret access key. the secret access key is shown only when the key is created, so store it securely and never paste it into public notes, github repositories, or screenshots.

#### list access keys for a user

```bash
aws iam list-access-keys --user-name "$USER_NAME"
```

this shows metadata such as access key ids, status, and creation dates. it does not reveal the secret access key.

#### check a specific access key's last-used information

```bash
aws iam get-access-key-last-used --access-key-id "AKIAEXAMPLEKEYID"
```

replace the example with the real access key id. this command helps investigate when and where a key was last used, although the returned information may not cover every detail of its usage.

#### deactivate an access key

before deleting a key, you can deactivate it:

```bash
aws iam update-access-key --user-name "$USER_NAME" --access-key-id "AKIAEXAMPLEKEYID" --status Inactive
```

this is useful during key rotation or incident investigation because the key can be reactivated if needed and appropriate.

#### reactivate an access key

```bash
aws iam update-access-key --user-name "$USER_NAME" --access-key-id "AKIAEXAMPLEKEYID" --status Active
```

only reactivate a key after confirming that it is safe to use.

#### delete an access key

```bash
aws iam delete-access-key --user-name "$USER_NAME" --access-key-id "AKIAEXAMPLEKEYID"
```

deletion is permanent. applications using that key will no longer be able to authenticate with it.

an iam user can have at most two access keys at a time. when rotating a key, create and test the replacement, update the application, deactivate the old key, verify that nothing depends on it, and then delete it.

<br>


### 16.6.11 aws account alias management

an aws account alias is a friendly name for your aws account's iam sign-in url. it does not rename the account or change the account id.

for example, instead of using an account-id-based sign-in url, an organization might use a url containing its chosen account alias.

#### create an account alias

```bash
aws iam create-account-alias --account-alias "my-devops-lab"
```

the alias must satisfy aws naming requirements and must be available for use.

#### list account aliases

```bash
aws iam list-account-aliases
```

an account can have multiple aliases, but each alias must be unique across aws.

#### delete an account alias

```bash
aws iam delete-account-alias --account-alias "my-devops-lab"
```

deleting an alias removes that friendly name. it does not delete the aws account or its iam users.

practical example: an organization might use different account aliases for its development and production accounts to make the console sign-in process easier to recognize.

<br>



### 16.6.12 quick reference — create, get, list, and delete commands

the following table summarizes the main commands covered in these notes.

| resource or operation   | create or add          | get or list                               | delete or remove         |
| ----------------------- | ---------------------- | ----------------------------------------- | ------------------------ |
| iam user                | `create-user`          | `get-user`, `list-users`                  | `delete-user`            |
| iam group               | `create-group`         | `get-group`, `list-groups`                | `delete-group`           |
| user membership         | `add-user-to-group`    | `list-groups-for-user`                    | `remove-user-from-group` |
| managed policy          | `create-policy`        | `get-policy`, `list-policies`             | `delete-policy`          |
| user policy attachment  | `attach-user-policy`   | `list-attached-user-policies`             | `detach-user-policy`     |
| group policy attachment | `attach-group-policy`  | `list-attached-group-policies`            | `detach-group-policy`    |
| role policy attachment  | `attach-role-policy`   | `list-attached-role-policies`             | `detach-role-policy`     |
| user inline policy      | `put-user-policy`      | `get-user-policy`, `list-user-policies`   | `delete-user-policy`     |
| group inline policy     | `put-group-policy`     | `get-group-policy`, `list-group-policies` | `delete-group-policy`    |
| role inline policy      | `put-role-policy`      | `get-role-policy`, `list-role-policies`   | `delete-role-policy`     |
| iam role                | `create-role`          | `get-role`, `list-roles`                  | `delete-role`            |
| console login profile   | `create-login-profile` | `get-login-profile`                       | `delete-login-profile`   |
| access key              | `create-access-key`    | `list-access-keys`                        | `delete-access-key`      |
| account alias           | `create-account-alias` | `list-account-aliases`                    | `delete-account-alias`   |

these are cli command names, not complete commands. each operation requires the relevant parameters, such as a username, group name, policy arn, or role name.

also, some iam resources have additional operations. for example, you can use `update-login-profile` to reset a user's password, `update-access-key` to activate or deactivate a key, and `get-policy-version` to inspect a managed policy's permissions.

<br>



### 16.6.13 important troubleshooting and safety notes

1\. access denied

if a command returns `AccessDenied`, check which identity you are using:

```bash
aws sts get-caller-identity
```

the current identity must have permission to perform the requested operation. having access to the aws console does not automatically mean you have permission to administer iam.

2\. entity already exists

if you try to create a user, group, role, or account alias that already exists, aws may return an error. check the existing resource with its appropriate `get` or `list` command before creating it again.

3\. resource cannot be deleted

iam resources can have dependencies. for example, a user may belong to several groups or have attached policies and access keys. inspect those dependencies before deleting the resource.

4\. understand the difference between managed and inline policies

- `detach-user-policy` removes an attachment to a managed policy.
- `delete-user-policy` removes an inline policy from a user.
- `delete-policy` deletes a customer-managed policy itself, after its dependencies have been removed.

these commands are not interchangeable.

5\. do not grant excessive permissions for practice

avoid attaching `AdministratorAccess` to users simply to make commands work. use a dedicated lab identity with only the permissions required for your exercise. also remember that a permissions policy containing `Allow` does not necessarily guarantee access: explicit denies, permissions boundaries, service control policies, resource policies, and other applicable controls can restrict access.

