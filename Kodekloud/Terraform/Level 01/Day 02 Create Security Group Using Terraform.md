# Terraform Level 1, Task 2: Building a Virtual Firewall with Code

This task creates an AWS security group with Terraform. It is the first resource in this series that contains nested blocks, which are rule definitions written inside the resource. The notes below cover how to find the right resource and its arguments, how to write inbound rules, how to read the plan, how to verify the result from the AWS side, and a few behaviors of the security group resource that surprise beginners.

**The Task**

All code must be in a single file named main.tf, inside the project directory. The security group must be named nautilus-sg and must have the description Security group for Nautilus App Servers. It must have two inbound rules. One allows TCP traffic on port 80 from anywhere, and the other allows TCP traffic on port 22 from anywhere, with both sources written as 0.0.0.0/0.

**Background: What a Security Group Is**

A security group is a virtual firewall attached to the network interface of an EC2 instance, and it decides which traffic may enter and leave. It is stateful, so when a connection is allowed in, the reply is automatically allowed out. It supports only allow rules, and anything not allowed is dropped. Inbound rules are called ingress rules, and outbound rules are called egress rules. Each rule has a protocol, a port range, and a source for inbound rules or a destination for outbound rules, which is most often a CIDR block. The value 0.0.0.0/0 means every IPv4 address on the internet, and it is a block of 2 to the power 32 addresses, since no bits are fixed. Port 80 is HTTP, and port 22 is SSH. A security group always belongs to a VPC, which is the private network in which the instances run. These ideas were covered in detail in the AWS Day 02 notes, where the same group was created with the CLI.

**The Given provider.tf**

The directory already holds a provider.tf file, along with a README. It contains a terraform block that pins the AWS provider to version 5.91.0, and a provider block that sets the region to us-east-1, skips the credential and account checks, and redirects every service endpoint to http://aws:4566. That address is LocalStack, a tool that imitates the AWS APIs on a local machine, so nothing in this lab touches a real AWS account. Because Terraform merges all .tf files in a directory, the provider configuration already exists, and main.tf must contain only the resource. Writing a second provider block in main.tf makes init fail with Duplicate provider configuration, and it would also discard the LocalStack endpoints from the active configuration, so it must be avoided. The version of main.tf shown in some rough notes, which begins with a provider "aws" block, only works in an empty directory.

The command terraform providers confirms what the configuration needs.

```bash
TF_LOG=debug terraform providers
```

The result is a one-item tree showing provider[registry.terraform.io/hashicorp/aws] 5.91.0. The debug lines at the top are the usual start-up messages, with the Terraform version 1.11.0, the check for the CLI configuration file /home/bob/.terraformrc, which does not exist, and the list of local plugin folders, which are empty. The directory listing at this point has only README.MD and provider.tf, because main.tf does not exist yet and the plugin is not installed.

**Initializing the Project**

```bash
TF_LOG=debug terraform init
```

The log shows the same sequence as in earlier labs. Terraform asks the registry for its service address list, requests the versions of hashicorp/aws, and selects 5.91.0 because that exact version is pinned. It requests the download details for linux and amd64, fetches the SHA256SUMS file and its signature from releases.hashicorp.com, verifies the signature, and prints Installed hashicorp/aws v5.91.0 (signed by HashiCorp). The warning about an expired OpenPGP key is a known, harmless message. The result is the hidden folder .terraform, which holds the provider program at the path .terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/, and the file .terraform.lock.hcl, which records the exact version and checksums. The tree view of the directory now shows .terraform, the lock file, README.MD, and provider.tf.

**Finding the Right Resource Type**

The AWS provider has more than a thousand resource types, so searching the schema is the quickest way to find the right one.

```bash
terraform providers schema -json | jq ".provider_schemas[].resource_schemas | keys[]" | grep -i security_group
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq ".provider_schemas[].resource_schemas | keys[]" | grep -i security_group
"aws_default_security_group"
"aws_medialive_input_security_group"
"aws_security_group"
"aws_security_group_rule"
"aws_vpc_endpoint_security_group_association"
"aws_vpc_security_group_egress_rule"
"aws_vpc_security_group_ingress_rule"
"aws_vpc_security_group_vpc_association"

bob@iac-server ~/terraform via 💠 default ➜ 
```

The output lists the following types: aws_default_security_group, aws_medialive_input_security_group, aws_security_group, aws_security_group_rule, aws_vpc_endpoint_security_group_association, aws_vpc_security_group_egress_rule, aws_vpc_security_group_ingress_rule, and aws_vpc_security_group_vpc_association. They have different jobs. The type aws_security_group creates the group itself, and it can also hold rules inside it. The type aws_security_group_rule is the older way of adding a single rule to an existing group, and the two newer types, aws_vpc_security_group_ingress_rule and aws_vpc_security_group_egress_rule, are the current recommended way, with one resource per rule. The type aws_default_security_group does not create a group but adopts the default group that every VPC already has, so that its rules can be managed. The remaining types are for special cases such as VPC endpoints and MediaLive. For this task, aws_security_group with inline ingress blocks is the intended answer.

**Reading the Schema of the Resource**

```bash
terraform providers schema -json | jq '.provider_schemas["registry.terraform.io/hashicorp/aws"].resource_schemas["aws_security_group"].block.attributes'
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq '.provider_schemas["registry.terraform.io/hashicorp/aws"].resource_schemas["aws_security_group"].block.attributes'
{
  "arn": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "description": {
    "type": "string",
    "description_kind": "plain",
    "optional": true
  },
  "egress": {
    "type": [
      "set",
      [
        "object",
        {
          "cidr_blocks": [
            "list",
            "string"
          ],
          "description": "string",
          "from_port": "number",
          "ipv6_cidr_blocks": [
            "list",
            "string"
          ],
          "prefix_list_ids": [
            "list",
            "string"
          ],
          "protocol": "string",
          "security_groups": [
            "set",
            "string"
          ],
          "self": "bool",
          "to_port": "number"
        }
      ]
    ],
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "id": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "ingress": {
    "type": [
      "set",
      [
        "object",
        {
          "cidr_blocks": [
            "list",
            "string"
          ],
          "description": "string",
          "from_port": "number",
          "ipv6_cidr_blocks": [
            "list",
            "string"
          ],
          "prefix_list_ids": [
            "list",
            "string"
          ],
          "protocol": "string",
          "security_groups": [
            "set",
            "string"
          ],
          "self": "bool",
          "to_port": "number"
        }
      ]
    ],
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "name": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "name_prefix": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "owner_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "revoke_rules_on_delete": {
    "type": "bool",
    "description_kind": "plain",
    "optional": true
  },
  "tags": {
    "type": [
      "map",
      "string"
    ],
    "description_kind": "plain",
    "optional": true
  },
  "tags_all": {
    "type": [
      "map",
      "string"
    ],
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "vpc_id": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  }
}

bob@iac-server ~/terraform via 💠 default ➜ 
```

The output lists each attribute with its type and flags. The descriptions are missing in this version of the output, because the AWS provider does not ship them in the schema, so the registry documentation is the place to read the explanations. The flags are still useful. The attribute name is optional and computed, which means it may be set, and if it is left out, Terraform generates a unique name. The attribute name_prefix is the alternative, where Terraform adds a random suffix to a prefix given by the user. The two cannot be used together. The attribute description is optional, but it has a default of Managed by Terraform when it is omitted. The attributes ingress and egress are optional and computed, and both have the type set of objects, where each object has the keys cidr_blocks, description, from_port, ipv6_cidr_blocks, prefix_list_ids, protocol, security_groups, self, and to_port. The attribute vpc_id is optional and computed, and when omitted, the default VPC of the region is used. The attribute revoke_rules_on_delete is an optional boolean, and tags is an optional map of strings. The attributes arn, owner_id, and tags_all are computed only, so they are filled in by the provider after creation, and id is both optional and computed.

A word on the types in this output helps in reading them. The type string is text and number is a number. A list is an ordered collection, as in ["0.0.0.0/0"], and a set is a collection with no order and no duplicates. A map is a group of key and value pairs, such as tags. An object is a collection of named fields of different types, which is how a single rule is described. So ingress is a set of rule objects, which means the order of the rules does not matter, and Terraform does not see a change if they are reordered.

**Writing main.tf**

```hcl
resource "aws_security_group" "nautilus_sg_resource" {
  name        = "nautilus-sg"
  description = "Security group for Nautilus App Servers"

  ingress {
    description = "Allow HTTP inbound"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Allow SSH inbound"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

The resource block has the type aws_security_group and the local name nautilus_sg_resource. The local name exists only inside Terraform, and together with the type it forms the address aws_security_group.nautilus_sg_resource. The argument name is a different thing, because it sets the name that appears in AWS, which here is nautilus-sg. Mixing these two up is a common confusion. The local name could be anything, such as nautilus_sg, without any effect on AWS.

Each ingress block describes one rule. The block ingress is repeated once for each rule, and the repeated blocks together form the set of rules. The argument from_port and to_port form a port range, and for a single port both are the same number. The argument protocol is tcp, and other valid values are udp, icmp, and -1, which means all protocols, and for -1 the ports must be 0. The argument cidr_blocks is a list, so even a single address needs square brackets. The argument description inside a rule is optional, and it appears in the AWS console next to the rule, which helps whoever reads the rules later.

There is one detail in how the schema and the code relate. The schema above shows ingress as an attribute of a set type, but the code writes it as repeating blocks, not as ingress = [ ... ]. The AWS provider is built on an older plugin framework that allows a set of objects to be written in block form. It also means that every field in a rule is optional when written as a block, and the plan fills missing ones with empty defaults, which explains why the plan below shows ipv6_cidr_blocks = [] and self = false without them appearing in the code.

**Validate, Plan, and Apply**

```bash
terraform validate
```

This returns Success! The configuration is valid, which means the syntax is correct, the arguments are known to the schema, and the types are correct. It does not contact AWS, so it cannot detect problems like a duplicate name.

```bash
terraform plan
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_security_group.nautilus_sg_resource will be created
  + resource "aws_security_group" "nautilus_sg_resource" {
      + arn                    = (known after apply)
      + description            = "Security group for Nautilus App Servers"
      + egress                 = (known after apply)
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "Allow HTTP inbound"
              + from_port        = 80
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 80
            },
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "Allow SSH inbound"
              + from_port        = 22
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 22
            },
        ]
      + name                   = "nautilus-sg"
      + name_prefix            = (known after apply)
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + tags_all               = (known after apply)
      + vpc_id                 = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.

bob@iac-server ~/terraform via 💠 default ➜ 
```

The plan prints the single resource with a plus sign, meaning create. In the plan, the arguments from the code appear with their values, namely the name, the description, and both rules. The attributes marked known after apply are the ones only AWS can supply, which are arn, id, owner_id, tags_all, name_prefix, and the egress set. The vpc_id is also marked known after apply, because it was not given and the provider resolves the default VPC at apply time. The line revoke_rules_on_delete = false shows the provider default. The summary reads Plan: 1 to add, 0 to change, 0 to destroy. The note at the end explains that the plan was not saved with -out, so apply may recompute it.

```bash
terraform apply --auto-approve
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform apply --auto-approve

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_security_group.nautilus_sg_resource will be created
  + resource "aws_security_group" "nautilus_sg_resource" {
      + arn                    = (known after apply)
      + description            = "Security group for Nautilus App Servers"
      + egress                 = (known after apply)
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "Allow HTTP inbound"
              + from_port        = 80
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 80
            },
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = "Allow SSH inbound"
              + from_port        = 22
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 22
            },
        ]
      + name                   = "nautilus-sg"
      + name_prefix            = (known after apply)
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + tags_all               = (known after apply)
      + vpc_id                 = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.
aws_security_group.nautilus_sg_resource: Creating...
aws_security_group.nautilus_sg_resource: Creation complete after 1s [id=sg-420c6c684db86ebd6]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

bob@iac-server ~/terraform via 💠 default ➜  
```

Apply runs the plan again and then executes it without asking for confirmation, because of the --auto-approve option. Both the single and double hyphen forms of long options are accepted by Terraform. This option is convenient in labs and automation, but with real infrastructure, a manual review of the plan before approving is the safer habit. The output shows Creating... and then Creation complete after 1s [id=sg-420c6c684db86ebd6], and finally Apply complete! Resources: 1 added, 0 changed, 0 destroyed. For this resource, the id is the security group ID that AWS assigned, and security group IDs begin with sg-. Internally, the provider makes a CreateSecurityGroup call and then AuthorizeSecurityGroupIngress calls to add the rules, and then reads the group back. The debug flow is the same as in the earlier labs, with the validation walk, the plan walk, the graph walk for apply, and the provider processes started and stopped around each step, so it is not repeated here.

**Verifying Through the AWS CLI**

Terraform's own success message is one proof, but checking from the AWS side is an independent one. The first command shows which identity the CLI is using.

```bash
aws sts get-caller-identity
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  aws sts get-caller-identity
{
    "UserId": "AKIAIOSFODNN7EXAMPLE",
    "Account": "000000000000",
    "Arn": "arn:aws:iam::000000000000:root"
}
```

The result shows the account 000000000000 and the user ARN arn:aws:iam::000000000000:root, together with the user ID AKIAIOSFODNN7EXAMPLE, which is the standard example key from the AWS documentation. These are the placeholder identity of the LocalStack emulator, which confirms that the CLI, too, is talking to the lab's simulated AWS and not a real account.

```bash
aws ec2 describe-vpcs
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  aws ec2 describe-vpcs
{
    "Vpcs": [
        {
            "OwnerId": "000000000000",
            "InstanceTenancy": "default",
            "Ipv6CidrBlockAssociationSet": [],
            "CidrBlockAssociationSet": [
                {
                    "AssociationId": "vpc-cidr-assoc-e1cf2a85b3d59d1fe",
                    "CidrBlock": "172.31.0.0/16",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": true,
            "Tags": [],
            "VpcId": "vpc-cd65e3a0ecc78fcf1",
            "State": "available",
            "CidrBlock": "172.31.0.0/16",
            "DhcpOptionsId": "default"
        }
    ]
}
```

This shows one VPC, with CidrBlock 172.31.0.0/16, IsDefault true, and the VpcId vpc-cd65e3a0ecc78fcf1. This is the default VPC that the provider chose, since the code did not name a VPC.

```bash
aws ec2 describe-security-groups
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  aws ec2 describe-security-groups 
{
    "SecurityGroups": [
        {
            "GroupId": "sg-2f9196f73368ff357",
            "IpPermissionsEgress": [
                {
                    "IpProtocol": "-1",
                    "UserIdGroupPairs": [],
                    "IpRanges": [
                        {
                            "CidrIp": "0.0.0.0/0"
                        }
                    ],
                    "Ipv6Ranges": [],
                    "PrefixListIds": []
                }
            ],
            "Tags": [],
            "VpcId": "vpc-cd65e3a0ecc78fcf1",
            "SecurityGroupArn": "arn:aws:ec2:us-east-1:000000000000:security-group/sg-2f9196f73368ff357",
            "OwnerId": "000000000000",
            "GroupName": "default",
            "Description": "default VPC security group",
            "IpPermissions": []
        },
        {
            "GroupId": "sg-420c6c684db86ebd6",
            "IpPermissionsEgress": [],
            "Tags": [],
            "VpcId": "vpc-cd65e3a0ecc78fcf1",
            "SecurityGroupArn": "arn:aws:ec2:us-east-1:000000000000:security-group/sg-420c6c684db86ebd6",
            "OwnerId": "000000000000",
            "GroupName": "nautilus-sg",
            "Description": "Security group for Nautilus App Servers",
            "IpPermissions": [
                {
                    "IpProtocol": "tcp",
                    "FromPort": 22,
                    "ToPort": 22,
                    "UserIdGroupPairs": [],
                    "IpRanges": [
                        {
                            "Description": "Allow SSH inbound",
                            "CidrIp": "0.0.0.0/0"
                        }
                    ],
                    "Ipv6Ranges": [],
                    "PrefixListIds": []
                },
                {
                    "IpProtocol": "tcp",
                    "FromPort": 80,
                    "ToPort": 80,
                    "UserIdGroupPairs": [],
                    "IpRanges": [
                        {
                            "Description": "Allow HTTP inbound",
                            "CidrIp": "0.0.0.0/0"
                        }
                    ],
                    "Ipv6Ranges": [],
                    "PrefixListIds": []
                }
            ]
        }
    ]
}
```

The output shows two groups, both in that VPC. The first, with GroupName default, is the default security group that exists in every VPC. It has no inbound rules and one outbound rule allowing everything, which is the usual state of a fresh default group. The second is the new one, with GroupName nautilus-sg, the right description, and the GroupId matching the id from apply, sg-420c6c684db86ebd6. Its IpPermissions list contains the two inbound rules, TCP from port 22 to 22 and TCP from port 80 to 80, each with the CIDR 0.0.0.0/0 and the description that was given in the code. The details of one rule are visible in the next command.

```bash
aws ec2 describe-security-group-rules
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  aws ec2 describe-security-group-rules
{
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-1bb558808a76745ef",
            "GroupId": "sg-2f9196f73368ff357",
            "IsEgress": true,
            "IpProtocol": "-1",
            "FromPort": -1,
            "ToPort": -1,
            "CidrIpv4": "0.0.0.0/0",
            "Tags": []
        },
        {
            "SecurityGroupRuleId": "sgr-837e327ba033fd595",
            "GroupId": "sg-420c6c684db86ebd6",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "CidrIpv4": "0.0.0.0/0",
            "Description": "Allow SSH inbound",
            "Tags": []
        },
        {
            "SecurityGroupRuleId": "sgr-af0e2630e458c7737",
            "GroupId": "sg-420c6c684db86ebd6",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 80,
            "ToPort": 80,
            "CidrIpv4": "0.0.0.0/0",
            "Description": "Allow HTTP inbound",
            "Tags": []
        }
    ]
}
```

This lists every rule as a separate object with its own rule ID, beginning with sgr-. The default group has one egress rule, with IsEgress true, IpProtocol -1, FromPort and ToPort of -1, and CidrIpv4 0.0.0.0/0. The new group has two rules with IsEgress false, the TCP rules for ports 22 and 80, with their descriptions. The value -1 for the ports means all ports, and it is used for rules with the protocol set to all. To see only the new group's rules, a filter can be added.

```bash
aws ec2 describe-security-groups --group-names nautilus-sg \
  --query "SecurityGroups[0].IpPermissions[].[IpProtocol,FromPort,ToPort,IpRanges[0].CidrIp]" --output table
```

**The State After Apply**

The state file terraform.tfstate now records the group, its rules, and its ID. The commands terraform state list and terraform state show aws_security_group.nautilus_sg_resource read it in a friendly form. A repeated terraform plan should now print No changes. Your infrastructure matches the configuration, which proves that the code, the state, and AWS agree. The state file should never be committed to Git, and its use as a backend and its protection were covered in the earlier notes.

**Common Pitfalls**

The first pitfall is a duplicate name. Security group names must be unique inside a VPC, so if a group called nautilus-sg already exists, the apply fails with an InvalidGroup.Duplicate error from the service. The plan cannot see this, because only AWS knows what exists, and it must be solved by choosing another name or removing the old group. The second pitfall is forgetting the square brackets around cidr_blocks, which gives a type error, because the argument expects a list. The third is a repeated provider block, which was described above. The fourth is confusing the local resource name with the name argument. The fifth is an error in the rules themselves, such as setting from_port higher than to_port, or using a protocol of -1 with ports other than 0.

**Extra Practical Points Worth Remembering**

The first point is a correction about outbound rules. A group created in the console or through the CLI automatically receives an allow-all outbound rule, but a group created by the Terraform resource does not. The provider removes that default rule when it creates the group, and the describe output above confirms it, because nautilus-sg has an empty IpPermissionsEgress list, unlike the default group in the same output. This means an instance using this group could accept web and SSH connections, but it could not start any connection of its own, such as downloading updates or calling an API. This is why the plan shows egress as known after apply and not as a rule. The task did not ask for an outbound rule, so none was added, but in real projects it is a classic cause of mysterious timeouts. The fix is an explicit block.

```hcl
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
```

The statement in the rough notes that a security group allows all outbound traffic by default is therefore true for AWS itself, but not for groups made with this Terraform resource.

The second point is that inline rules are authoritative. Terraform treats the ingress and egress blocks in this resource as the complete list of rules. If someone later adds a rule by hand in the console, the next plan shows it as drift and proposes to remove it, and if rules are also managed through separate resources, the two fight each other. So rules should be managed in exactly one way for each group, either inline or with separate rule resources, and not both. For new code, the AWS provider documentation recommends the separate resources aws_vpc_security_group_ingress_rule and aws_vpc_security_group_egress_rule, because they manage one rule each, they allow one source per rule, and they avoid some of the ordering problems of inline sets. The same group in that style looks like this.

```hcl
resource "aws_security_group" "nautilus_sg_resource" {
  name        = "nautilus-sg"
  description = "Security group for Nautilus App Servers"
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.nautilus_sg_resource.id
  description       = "Allow HTTP inbound"
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
}
```

Note how the rule resource refers to the group through aws_security_group.nautilus_sg_resource.id. This reference passes the group ID and also creates the dependency, so Terraform builds the group first. The task itself required inline rules in a single resource, so the first form is the answer to submit.

The third point is that name and description cannot be changed in place. Changing either forces Terraform to destroy the group and create a new one, which the plan marks as -/+ with the note forces replacement. A group that is attached to instances cannot be deleted, so such a change fails or hangs on a real system. This is why the description should be chosen carefully at the beginning. Using the argument name_prefix together with the lifecycle setting create_before_destroy is the usual pattern when replacements must be possible, because a new group is created with a fresh name before the old one is removed.

```hcl
  lifecycle {
    create_before_destroy = true
  }
```

The fourth point is the argument revoke_rules_on_delete. When it is true, Terraform removes all rules from the group before deleting it. This helps when two groups refer to each other in their rules, because AWS refuses to delete a group that another group's rule still points to. The default is false.

The fifth point is tags. Adding tags = { Name = "nautilus-sg" } gives the group a Name tag, which is what the console shows in its Name column. The attribute tags_all in the plan is the union of the resource's own tags and any default tags set in the provider block.

The sixth point is IPv6. The argument cidr_blocks accepts only IPv4 ranges, and the IPv6 internet, written ::/0, needs the separate argument ipv6_cidr_blocks = ["::/0"]. Opening port 80 for IPv4 does not open it for IPv6 clients.

The seventh point is about safer rules. Opening SSH to 0.0.0.0/0 is acceptable in a lab but risky in production, because automated scanners attack port 22 constantly. A better design restricts the SSH source to a known office or VPN range, or to another security group through the security_groups argument, such as a group of a bastion host. A rule that refers to a group instead of an address keeps working when IP addresses change.

The eighth point is variables, which make the code reusable. The group name, ports, and allowed ranges can be moved into variable blocks, and the same code can then serve several environments. Outputs expose the result, for example output "sg_id" { value = aws_security_group.nautilus_sg_resource.id } prints the group ID after apply, and a later Terraform configuration or an EC2 resource can use it. The command terraform output prints it again at any time.

The ninth point is cleanup. The command terraform destroy removes the group, and Terraform first revokes the rules and then deletes the group, and it needs the group to be unused. Since the lab environment is simulated, nothing real is charged, but it is a good habit to destroy test resources.

**Key Outcome**

At the end of this task, a security group named nautilus-sg exists in the default VPC, with the description Security group for Nautilus App Servers and two inbound rules, TCP port 80 and TCP port 22, both open to 0.0.0.0/0. It was created from one main.tf file using one resource block with two nested ingress blocks, and it was verified in three ways, by the successful apply, by the describe commands against AWS, and by an empty second plan. Along the way, several things became clear. Resource types and their arguments can be discovered offline from the provider schema. The flags optional, required, and computed in the schema say what the author must write and what AWS will fill in. A security group created by Terraform starts with no outbound rule unless one is written, and inline rules are the single source of truth for the group.
