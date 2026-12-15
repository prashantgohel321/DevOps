**Cloud (AWS) Day 17: Creating an IAM User Group**

This task is about creating an IAM user group. IAM stands for **Identity and Access Management**, which is the AWS service that decides *who can sign in to an account* and *what each of them is allowed to do*. A group is a collection of IAM users, and its purpose is to give permissions to many users at once. Instead of editing the permissions of every person one by one, you attach permissions to the group, and everyone inside the group receives them. This makes access management scalable, consistent, and easier to audit. The task itself is small, but IAM is the foundation of every other AWS service, so these notes also explain the surrounding concepts in detail.

<br>
<br>

**The Task**

The resource to create is an IAM user group named `iamgroup_john`. IAM is a global service, which means groups are not tied to any region. The lab instructions mention us-east-1 as the working region, and the CLI uses that setting only to decide which endpoint to contact, so the group that gets created is visible from every region.

<br>
<br>

**IAM Concepts Behind the Task**

Every action in AWS answers two questions. The first is authentication, which asks who you are, and the second is authorization, which asks what you are allowed to do. IAM handles both. A useful comparison is an office building. The identity card at the gate proves who you are, and the access rights printed in your card decide which floors and rooms you can enter.

The root user is the identity created with the account itself, using the email address that opened the account. It has unlimited power that cannot be restricted, so it should be protected with MFA, which is a second proof of identity such as a code from an authenticator app, and it should be used only for the few tasks that require it. Daily work must be done with other identities.

An IAM user is a permanent identity for one person or one application. It can have a password for the console and access keys for the CLI and programs, and a new user has no permissions at all until some are granted. An IAM group is a container of users, used only to organize permissions. A group is not an identity, which means you cannot sign in as a group, and a group has no password or keys of its own. An IAM role is an identity with permissions but no permanent credentials. It is assumed temporarily by a user, an application, an EC2 instance, or another AWS service, and AWS then issues short-lived credentials. Roles are the preferred way for servers and services to get access, because there are no long-term secrets to leak.

A **policy** is a document, written in JSON, that lists permissions. Permissions are attached to users, groups, or roles, which are called principals once they are acting. A policy has statements, and each statement has an Effect, which is Allow or Deny, a list of Actions such as `s3:ListBucket`, a list of Resources it applies to, and optionally Conditions, such as a required source IP range or the requirement that MFA was used. A small example that lets a group read from one bucket looks like this.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetObject"],
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"]
    }
  ]
}
```

The Version value 2012-10-17 is not a date of the policy. It is the version of the policy language, and it should always be written exactly like this.

Policies come in different kinds. **AWS managed policies** are created and maintained by AWS, such as `ReadOnlyAccess` or `AmazonS3FullAccess`, and they update automatically when AWS adds new services. **Customer managed policies** are written by you and can be reused across many groups and users. **Inline policies** are embedded directly inside one user, group, or role, and they disappear with it. **Identity-based policies**, which are attached to users, groups, and roles, say what that identity can do. **Resource-based policies** are attached to a resource, such as an S3 bucket, and say who can use that resource. Groups can carry identity-based policies only.

When AWS evaluates a request, the rules are simple and worth memorizing. Everything is denied by default. An explicit Allow in any applicable policy opens the permission. An explicit Deny in any policy always wins over every Allow. So the final permission of a person is the combination of everything allowed by all the policies that apply to them, minus anything that is explicitly denied.

<br>
<br>

**Understanding the ARN**

The command output contains an ARN, the Amazon Resource Name, which is the unique global identifier of any AWS object. Its structure is `arn:partition:service:region:account-id:resource`. For this group it `reads arn:aws:iam::672261773768:group/iamgroup_john`. The partition aws is the standard AWS cloud. The service is iam. The region field is empty because IAM is global, which is why two colons appear together. The 672261773768 part is the 12-digit AWS account number, and group/iamgroup_john is the resource type and name. Policies refer to resources by their ARNs.

<br>
<br>


**Method 1: Using the AWS Management Console**

Open the console URL given with the lab credentials and log in with the provided username and password. In the search bar at the top, type IAM and open the IAM service. In the left navigation pane under Access management, click User groups, and then click the Create group button at the top right. In the form, enter iamgroup_john as the user group name. The sections for adding users and attaching permission policies are optional, and they can stay empty because the task did not ask for any users or policies. Scroll to the bottom and click Create user group. The console returns to the User groups page, and the new group should appear in the table.

Credentials like the lab username and password should never be copied into notes or repositories, even for a practice lab. Keep only the structure of the steps and not the secret values.

<br>
<br>


**Method 2: Using the AWS CLI**

The same work can be done from a terminal, and this is closer to real automation.

```bash
aws iam create-group --group-name iamgroup_john
```

```bash
aws-client ~ ➜  aws iam create-group --group-name iamgroup_john
{
    "Group": {
        "Path": "/",
        "GroupName": "iamgroup_john",
        "GroupId": "AGPAZZBPMTHEOF2C47GBZ",
        "Arn": "arn:aws:iam::672261773768:group/iamgroup_john",
        "CreateDate": "2026-12-15T00:56:57Z"
    }
}
```

The command sends a CreateGroup request to the IAM API. The response contains a Group object with several fields. The Path is /, which is the default location in the hierarchy, and it can be changed with the option --path, for example /developers/, to organize names like folders in a large company. The GroupName is the name given. The GroupId, here beginning with AGPA, is a unique identifier that never changes and is never reused. IAM identifiers start with a prefix that tells the type, such as AGPA for groups, AIDA for users, AROA for roles, and AKIA for long-term access keys. The Arn was explained above, and CreateDate is the creation time in UTC.

The name and the ID differ in an important way. If a group is deleted and another with the same name is created, the name is the same but the GroupId is different, and AWS treats them as different objects. This protects against someone inheriting old permissions by recreating a name.

<br>
<br>

**Verification**

The group can be checked by name.

```bash
aws iam get-group --group-name iamgroup_john
```

```bash
aws-client ~ ✖ aws iam get-group --group-name iamgroup_john
{
    "Users": [],
    "Group": {
        "Path": "/",
        "GroupName": "iamgroup_john",
        "GroupId": "AGPAZZBPMTHEOF2C47GBZ",
        "Arn": "arn:aws:iam::672261773768:group/iamgroup_john",
        "CreateDate": "2026-12-15T00:56:57Z"
    }
}
```

The output shows the same details, and an empty Users list, because nobody has been added yet. An empty group is perfectly valid. All the groups of the account can be listed in a table with a JMESPath query.

```bash
aws iam list-groups --query "Groups[*].[GroupName, GroupId, Arn]" --output table
```

```bash
aws-client ~ ➜  aws iam list-groups --query "Groups[*].[GroupName, GroupId, Arn]" --output table
---------------------------------------------------------------------------------------------
|                                        ListGroups                                         |
+---------------+-------------------------+-------------------------------------------------+
|  iamgroup_john|  AGPAZZBPMTHEOF2C47GBZ  |  arn:aws:iam::672261773768:group/iamgroup_john  |
+---------------+-------------------------+-------------------------------------------------+
```

The query means that for every item in the Groups list, only the name, ID, and ARN are shown, and the table output arranges them in columns, so this is handy for a quick check of what exists in an account.

<br>
<br>

**What Comes Next: Making the Group Useful**

A group does nothing until it has permissions and members, so it is worth practicing the full cycle. First, attach a policy to the group. Here an AWS managed read-only policy is used as an example.

```bash
aws iam attach-group-policy --group-name iamgroup_john --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

Notice that the ARN of an AWS managed policy has the word aws in the account position, because AWS owns it and not your account. Next, create a user and add it to the group.

```bash
aws iam create-user --user-name john
aws iam add-user-to-group --group-name iamgroup_john --user-name john
```

Then verify the relationships from both sides.

```bash
aws iam get-group --group-name iamgroup_john
aws iam list-groups-for-user --user-name john
aws iam list-attached-group-policies --group-name iamgroup_john
```

The first shows the members of the group, the second shows all groups that the user belongs to, and the third shows the managed policies attached to the group. To test whether the user would really be allowed an action, without performing it, use the policy simulator from the CLI.

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<account-id>:user/john \
  --action-names s3:ListAllMyBuckets ec2:TerminateInstances
```

The result shows allowed or implicitDeny for each action, so ReadOnlyAccess should allow the listing and refuse the termination. For checking which identity the CLI is currently using, run aws sts get-caller-identity, which prints the account, the user ID, and the ARN, and is a very useful habit before any change.

<br>
<br>


**Why Use Groups**

AWS best practice is to assign permissions to groups, and then place users in those groups, and not to attach policies directly to individual users. When a developer joins the company or changes teams, the administrator only adds or moves them between groups such as Developers, Admins, or ReadOnly, and does not edit their individual policies. This keeps access consistent and lowers the risk of permission drift, which is the slow buildup of random extra permissions on individual users, and of accidental over-privileging. Audits also become easy, because reviewing a few groups is much simpler than reviewing hundreds of users.

<br>
<br>


**Important Characteristics of IAM Groups**

Groups are global resources, just like users, and they are not tied to a region. A group can contain only users, so one group cannot be placed inside another group, which means there is no nesting, and the hierarchy of company teams must be modeled with several flat groups. A user can belong to several groups, up to 10 by default, and receives the combined permissions of all of them, with any explicit deny overriding allows.

<br>
<br>


**Extra Practical Points Worth Remembering**

The first point is that a group cannot be used as a principal in a resource-based policy. For example, an S3 bucket policy can name a user or a role in its Principal field, but it cannot name a group. To give a team access to a resource through its resource policy, a role must be used, or the access must be given through the identity-based policies of the group itself.

The second point is the set of limits. By default an account can have 300 groups, a group can have up to 10 managed policies attached, and a user can be in up to 10 groups. These are adjustable quotas, so they can be increased through a quota request. Group names can be up to 128 characters, may contain letters, numbers, and the characters plus, equals, comma, period, at sign, underscore, and hyphen, and they are case-insensitive for uniqueness, so Admins and admins cannot both exist. IAM groups also cannot be tagged, because tagging is not supported for them, so a clear naming convention is the main way to keep groups organized, for example by team or by function.

The third point is that IAM is eventually consistent. After creating a group, adding a user, or attaching a policy, the change can take a few seconds to spread across AWS, so a command run immediately afterwards may briefly not see it. If a new permission does not work at once, wait a moment before debugging.

The fourth point is deletion order. A group can be deleted only when it is empty, and the order of cleanup matters, since the command will otherwise fail with a DeleteConflict error.

```bash
aws iam remove-user-from-group --group-name iamgroup_john --user-name john
aws iam detach-group-policy --group-name iamgroup_john \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam delete-group --group-name iamgroup_john
```

Users must be removed from the group, any attached managed policies must be detached, and any inline policies must be deleted with aws iam delete-group-policy, before aws iam delete-group will succeed. Deleting a group does not delete its users, because they are separate identities.

The fifth point is least privilege, which is the core security principle of IAM. Give a group only the permissions its members need for their work, and nothing more. Starting with a wide policy such as AdministratorAccess because it is convenient is a common and dangerous mistake. It is better to start narrow and add permissions when something is denied, and the access analysis tools in IAM can later show which permissions were never used.

The sixth point is about how people sign in. For a company with many people, AWS recommends IAM Identity Center, which connects to the company's existing login system and gives temporary access, instead of creating permanent IAM users with passwords for everyone. IAM users and groups remain useful for small accounts, labs, and legacy setups. Where IAM users exist, MFA should be enabled for every user with console access, and long-term access keys should be avoided, or rotated regularly and deleted when unused. A group policy can even force MFA by denying every action except managing one's own MFA device when no MFA was used in the sign-in.

The seventh point is about the path option. A group created with --path /engineering/ gets the ARN arn:aws:iam::<account>:group/engineering/iamgroup_john, and policies can then target the whole path with a wildcard, such as group/engineering/*. The path is part of the ARN, so it cannot be changed without renaming the group, although the aws iam update-group command can change the name and path together, and doing so changes the ARN, which means any policy that mentions the old ARN must be updated.

<br>
<br>


**Key Outcome of This Step**

At the end of this task, an IAM user group named iamgroup_john exists in the account. It has no members and no permissions yet, which is exactly what was requested. It is a global resource, it is identified by a permanent group ID and ARN, and it is ready to receive policies and users, following the best practice of giving permissions through groups and not directly to individual users.
