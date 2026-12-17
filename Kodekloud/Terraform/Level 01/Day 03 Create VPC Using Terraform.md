# Terraform Level 1, Task 3: Building My First Cloud Network (VPC)

This task creates a VPC, the private network inside which every other AWS resource lives, using Terraform. The code is only a few lines long, but the task covers several important ideas. It shows how a provider validates arguments before any API call is made, why a CIDR block must follow strict rules, how a saved plan file works, and what AWS creates automatically along with a VPC. It also contains one mistake worth studying in detail, which is the CIDR block that was rejected by validation, and a second, quieter mistake in the value that replaced it.

<br>
<br>

**The Task**

The VPC must be created from a single main.tf file, in the us-east-1 region, with an IPv4 CIDR block and a Name tag. The task statement uses the name datacenter-vpc, while the session shown in the logs used devops-vpc, so the name from the task statement is the one to submit. The directory already contains provider.tf, which pins the AWS provider to version 5.91.0, sets the region to us-east-1, and redirects every service endpoint to http://aws:4566. That address belongs to LocalStack, a tool that imitates the AWS APIs locally, so nothing in this lab reaches a real AWS account. Since provider.tf already holds the provider configuration, main.tf must contain only the resource and no provider block.

<br>
<br>


**VPC Background in Brief**

A VPC, a Virtual Private Cloud, is<mark><b> a logically isolated network inside one AWS region</b></mark>. It works like a private compound that is rented inside a very large shared city. Its address range is chosen by the user, and that range is what a CIDR block describes. In the notation 10.0.0.0/16, the part before the slash is the network address, and the number after the slash is the prefix length, which says how many of the 32 bits of an IPv4 address are fixed as the network portion. The remaining bits are free for individual hosts, so the block holds 2 to the power of 32 minus the prefix length addresses. A /16 holds 65,536 addresses, a /24 holds 256, and a /28 holds 16. The detailed explanation of CIDR, subnets, route tables, and gateways was given in the AWS Day 03 networking notes, and those ideas are used here without repeating all of them.

<br>
<br>


**Initializing and Discovering the Resource**

```bash
TF_LOG=debug terraform init
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  tree -fa
.
├── ./README.MD
├── ./main.tf
└── ./provider.tf

0 directories, 3 files

bob@iac-server ~/terraform via 💠 default ➜  TF_LOG=debug terraform init
2026-12-17T01:44:27.174Z [INFO]  Terraform version: 1.11.0
2026-12-17T01:44:27.174Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-17T01:44:27.174Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-17T01:44:27.174Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-17T01:44:27.174Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-17T01:44:27.174Z [INFO]  Go runtime version: go1.23.3
2026-12-17T01:44:27.174Z [INFO]  CLI args: []string{"terraform", "init"}
2026-12-17T01:44:27.174Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-17T01:44:27.174Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-17T01:44:27.174Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-17T01:44:27.174Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-17T01:44:27.174Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-17T01:44:27.174Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-17T01:44:27.174Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-17T01:44:27.175Z [INFO]  CLI command args: []string{"init"}
Initializing the backend...
2026-12-17T01:44:27.175Z [DEBUG] checking for provisioner in "."
2026-12-17T01:44:27.185Z [DEBUG] checking for provisioner in "/usr/bin"
Initializing provider plugins...
- Finding hashicorp/aws versions matching "5.91.0"...
2026-12-17T01:44:27.185Z [DEBUG] Service discovery for registry.terraform.io at https://registry.terraform.io/.well-known/terraform.json
2026-12-17T01:44:27.208Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/aws/versions
2026-12-17T01:44:27.249Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/aws/5.91.0/download/linux/amd64
2026-12-17T01:44:27.261Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-aws/5.91.0/terraform-provider-aws_5.91.0_SHA256SUMS
2026-12-17T01:44:27.387Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-aws/5.91.0/terraform-provider-aws_5.91.0_SHA256SUMS.72D7468F.sig
- Installing hashicorp/aws v5.91.0...
2026-12-17T01:44:29.099Z [DEBUG] Provider signed by 34365D9472D7468F HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
2026-12-17T01:44:29.101Z [WARN]  expired openpgp key from HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
- Installed hashicorp/aws v5.91.0 (signed by HashiCorp)
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.

bob@iac-server ~/terraform via 💠 default ➜  tree -fa
.
├── ./.terraform
│   └── ./.terraform/providers
│       └── ./.terraform/providers/registry.terraform.io
│           └── ./.terraform/providers/registry.terraform.io/hashicorp
│               └── ./.terraform/providers/registry.terraform.io/hashicorp/aws
│                   └── ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0
│                       └── ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64
│                           ├── ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/LICENSE.txt
│                           └── ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
├── ./.terraform.lock.hcl
├── ./README.MD
├── ./main.tf
└── ./provider.tf

7 directories, 6 files
```

The log shows the familiar sequence. Terraform searches for local plugin folders and the CLI configuration file and finds none, contacts `registry.terraform.io`, selects the pinned version `5.91.0`, downloads the package for linux and amd64, verifies the checksum list and signature, and installs the provider into `.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/`. It also creates the lock file `.terraform.lock.hcl`. The warning about an expired OpenPGP key is a known harmless message. The tree view after init shows the folders `.terraform`, the lock file, `README.MD`, `main.tf`, and `provider.tf`.

To find the right resource type, the schema can be searched for the word vpc.

```bash
terraform providers schema -json | jq ".provider_schemas[].resource_schemas | keys[]" | grep vpc
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq ".provider_schemas[].resource_schemas | keys[]" |grep vpc
"aws_api_gateway_vpc_link"
"aws_apigatewayv2_vpc_link"
"aws_apprunner_vpc_connector"
"aws_apprunner_vpc_ingress_connection"
"aws_cloudfront_vpc_origin"
"aws_default_vpc"
"aws_default_vpc_dhcp_options"
"aws_ec2_local_gateway_route_table_vpc_association"
"aws_ec2_transit_gateway_vpc_attachment"
"aws_ec2_transit_gateway_vpc_attachment_accepter"
"aws_elasticsearch_vpc_endpoint"
"aws_msk_vpc_connection"
"aws_networkmanager_vpc_attachment"
"aws_opensearch_authorize_vpc_endpoint_access"
"aws_opensearch_vpc_endpoint"
"aws_opensearchserverless_vpc_endpoint"
"aws_quicksight_vpc_connection"
"aws_route53_vpc_association_authorization"
"aws_vpc"
"aws_vpc_block_public_access_exclusion"
"aws_vpc_block_public_access_options"
"aws_vpc_dhcp_options"
"aws_vpc_dhcp_options_association"
"aws_vpc_endpoint"
"aws_vpc_endpoint_connection_accepter"
"aws_vpc_endpoint_connection_notification"
"aws_vpc_endpoint_policy"
"aws_vpc_endpoint_private_dns"
"aws_vpc_endpoint_route_table_association"
"aws_vpc_endpoint_security_group_association"
"aws_vpc_endpoint_service"
"aws_vpc_endpoint_service_allowed_principal"
"aws_vpc_endpoint_service_private_dns_verification"
"aws_vpc_endpoint_subnet_association"
"aws_vpc_ipam"
"aws_vpc_ipam_organization_admin_account"
"aws_vpc_ipam_pool"
"aws_vpc_ipam_pool_cidr"
"aws_vpc_ipam_pool_cidr_allocation"
"aws_vpc_ipam_preview_next_cidr"
"aws_vpc_ipam_resource_discovery"
"aws_vpc_ipam_resource_discovery_association"
"aws_vpc_ipam_scope"
"aws_vpc_ipv4_cidr_block_association"
"aws_vpc_ipv6_cidr_block_association"
"aws_vpc_network_performance_metric_subscription"
"aws_vpc_peering_connection"
"aws_vpc_peering_connection_accepter"
"aws_vpc_peering_connection_options"
"aws_vpc_security_group_egress_rule"
"aws_vpc_security_group_ingress_rule"
"aws_vpc_security_group_vpc_association"
"aws_vpclattice_access_log_subscription"
"aws_vpclattice_auth_policy"
"aws_vpclattice_listener"
"aws_vpclattice_listener_rule"
"aws_vpclattice_resource_configuration"
"aws_vpclattice_resource_gateway"
"aws_vpclattice_resource_policy"
"aws_vpclattice_service"
"aws_vpclattice_service_network"
"aws_vpclattice_service_network_resource_association"
"aws_vpclattice_service_network_service_association"
"aws_vpclattice_service_network_vpc_association"
"aws_vpclattice_target_group"
"aws_vpclattice_target_group_attachment"
```

The result is a long list, since many resources have vpc in their names. The one needed is aws_vpc, and a few others are worth recognizing. The type aws_default_vpc does not create a VPC but takes over management of the default VPC that already exists in the region. The type aws_vpc_ipv4_cidr_block_association adds a secondary CIDR block to an existing VPC, and aws_vpc_ipv6_cidr_block_association does the same for IPv6. The type aws_vpc_dhcp_options defines a custom DHCP option set, which controls the DNS servers and domain name that instances receive, and aws_vpc_dhcp_options_association attaches it to a VPC. The types starting with aws_vpc_endpoint create private connections to AWS services, aws_vpc_peering_connection joins two VPCs, and the aws_vpc_ipam family manages address planning centrally through IPAM, the IP Address Manager. The types starting with aws_vpclattice belong to VPC Lattice, a separate service for connecting applications. Notice also what this search does not show. The subnet, internet gateway, and route table resources are named aws_subnet, aws_internet_gateway, and aws_route_table, which have no vpc in their names, so the search misses them, and a search term should always be matched to the real naming.

The attributes of aws_vpc can be read from the schema.

```bash
terraform providers schema -json | jq '.provider_schemas["registry.terraform.io/hashicorp/aws"].resource_schemas["aws_vpc"].block.attributes'
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  tree -fa .terraform
.terraform
└── .terraform/providers
    └── .terraform/providers/registry.terraform.io
        └── .terraform/providers/registry.terraform.io/hashicorp
            └── .terraform/providers/registry.terraform.io/hashicorp/aws
                └── .terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0
                    └── .terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64
                        ├── .terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/LICENSE.txt
                        └── .terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5

6 directories, 2 files


bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq '.provider_schemas["registry.terraform.io/hashicorp/aws"].resource_schemas["aws_vpc"].block.attributes'
{
  "arn": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "assign_generated_ipv6_cidr_block": {
    "type": "bool",
    "description_kind": "plain",
    "optional": true
  },
  "cidr_block": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "default_network_acl_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "default_route_table_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "default_security_group_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "dhcp_options_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "enable_dns_hostnames": {
    "type": "bool",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "enable_dns_support": {
    "type": "bool",
    "description_kind": "plain",
    "optional": true
  },
  "enable_network_address_usage_metrics": {
    "type": "bool",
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
  "instance_tenancy": {
    "type": "string",
    "description_kind": "plain",
    "optional": true
  },
  "ipv4_ipam_pool_id": {
    "type": "string",
    "description_kind": "plain",
    "optional": true
  },
  "ipv4_netmask_length": {
    "type": "number",
    "description_kind": "plain",
    "optional": true
  },
  "ipv6_association_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "ipv6_cidr_block": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "ipv6_cidr_block_network_border_group": {
    "type": "string",
    "description_kind": "plain",
    "optional": true,
    "computed": true
  },
  "ipv6_ipam_pool_id": {
    "type": "string",
    "description_kind": "plain",
    "optional": true
  },
  "ipv6_netmask_length": {
    "type": "number",
    "description_kind": "plain",
    "optional": true
  },
  "main_route_table_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
  },
  "owner_id": {
    "type": "string",
    "description_kind": "plain",
    "computed": true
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
  }
}
```

The flags in the output tell what is to be written and what is returned. The attribute `cidr_block` is optional and computed, which looks surprising for the most important setting. It is optional because the address range can instead come from an IPAM pool, using `ipv4_ipam_pool_id` together with `ipv4_netmask_length`, in which case AWS chooses the block and the attribute is filled in afterwards. For an ordinary VPC, `cidr_block` is simply set by hand. The attributes `enable_dns_support` and `enable_dns_hostnames` control whether instances in the VPC can resolve names through the Amazon DNS server and whether they receive DNS hostnames, and `instance_tenancy` chooses shared hardware, which is default, or dedicated hardware. The attribute `assign_generated_ipv6_cidr_block` asks AWS to attach an IPv6 block. The attribute tags is a map of strings, and `tags_all` is the combination of tags and any default tags from the provider. The attributes `arn`, `owner_id`, `default_network_acl_id`, `default_route_table_id`, `default_security_group_id`, `main_route_table_id`, and `dhcp_options_id` are computed only, so they are filled in by AWS, and the last four show something important, namely that creating a VPC also creates a network ACL, a route table, and a security group automatically, which is explained below.

<br>
<br>

**The First main.tf and Why It Failed**

```bash
resource "aws_vpc" "devops_vpc_resource" {
    cidr_block = "0.0.0.0/0"
    tags = {
        Name = "devops-vpc"
    }
}
```

Running validate on this code produced an error.

```bash
TF_LOG=debug terraform validate
```

```text
Error: expected "cidr_block" to contain a network Value with between 16 and 28 significant bits, got: 0

  with aws_vpc.devops_vpc_resource,
  on main.tf line 2, in resource "aws_vpc" "devops_vpc_resource":
   2:     cidr_block = "0.0.0.0/0"
```

The message has to be read word by word. Significant bits is the prefix length, the number after the slash, which is the count of leading bits that identify the network. The provider says that **the value must have between 16 and 28 significant bits**, and the value given, `0.0.0.0/0`, has `0`. So the range is wrong because **a VPC may only be a block from `/16` up to `/28`**. A `/16` is the largest allowed, with 65,536 addresses, and a `/28` is the smallest, with 16 addresses. AWS chose these limits so that a VPC is big enough to hold several subnets and small enough to be practical.

The value `0.0.0.0/0` is also the wrong idea in a deeper sense. It means every IPv4 address in the world, because none of its 32 bits is fixed. It is **used in routing and firewall rules as the catch-all**, for example a default route to the internet gateway or a security group rule that allows traffic from anywhere. It **describes the whole internet**, and so it cannot be the address range of one private network. In an earlier task, the same value was correctly used as the source in security group rules, and the confusion probably came from that. A network range must be a specific, private block, and the usual choices come from the private ranges reserved for internal use, which are `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. For this task, a block like `10.0.0.0/16` is the standard answer.

The debug log shows exactly where the error arises. During validate, Terraform starts the AWS provider program and then walks its dependency graph, where the log line Starting graph walk: walkValidate appears. For each resource, Terraform asks the provider to validate the configuration, through a call named ValidateResourceTypeConfig, and the log line shows it. The provider answers with a diagnostic whose severity is ERROR, naming the attribute cidr_block, and Terraform then reports vertex aws_vpc.devops_vpc_resource error. Notice what did not happen. No call to AWS was made, since validation is performed entirely inside the provider, using a check function attached to that attribute in the provider's code, which parses the text as a CIDR and counts its prefix length. This is why validate can catch some value problems and not others. A rule written into the provider, such as this length limit, is checked offline, while a rule known only to AWS, such as a name already taken, can only be found at apply time.

<br>
<br>

**The Replacement Value and Its Hidden Problem**

The code was then changed to this.

```bash
resource "aws_vpc" "devops_vpc_resource" {
    cidr_block = "0.0.0.0/16"
    tags = {
        Name = "devops-vpc"
    }
}
```

The validation now passes with Success! The configuration is valid. The reason is that 0.0.0.0/16 has 16 significant bits, and so it satisfies the provider's rule. But passing validation does not make the value a good one. The network address 0.0.0.0 belongs to the block 0.0.0.0/8, which is reserved for the meaning this network, and it is not a usable range for hosts. The creation also succeeded in the lab, but only because LocalStack accepts almost anything. Real AWS would very likely refuse such a range with an error of the InvalidVpc.Range kind, and even if it accepted it, instances would get addresses starting with 0.0, which cannot work properly in routing. The lesson is that validate checks the shape of a value, and only the real service checks its meaning. A correct value for this task is the following.

```bash
resource "aws_vpc" "datacenter_vpc_resource" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "datacenter-vpc"
  }
}
```

The resource block has the type aws_vpc and a local name, which is only a label inside the code, forming the address aws_vpc.datacenter_vpc_resource. The tag with the key Name is what the console shows as the name of the VPC, since a VPC has no separate name argument. The tags are written as a map, with curly braces and key and value pairs.

<br>
<br>

**terraform plan with a Saved Plan File**

```bash
TF_LOG=debug terraform plan -out=tfplan
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  TF_LOG=debug terraform plan -out=tfplan
2026-12-17T01:57:22.775Z [INFO]  Terraform version: 1.11.0
2026-12-17T01:57:22.775Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-17T01:57:22.775Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-17T01:57:22.775Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-17T01:57:22.775Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-17T01:57:22.775Z [INFO]  Go runtime version: go1.23.3
2026-12-17T01:57:22.775Z [INFO]  CLI args: []string{"terraform", "plan", "-out=tfplan"}
2026-12-17T01:57:22.775Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-17T01:57:22.775Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-17T01:57:22.775Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-17T01:57:22.775Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-17T01:57:22.775Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-17T01:57:22.775Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-17T01:57:22.775Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-17T01:57:22.775Z [INFO]  CLI command args: []string{"plan", "-out=tfplan"}
2026-12-17T01:57:23.148Z [DEBUG] checking for provisioner in "."
2026-12-17T01:57:23.151Z [DEBUG] checking for provisioner in "/usr/bin"
2026-12-17T01:57:23.151Z [INFO]  backend/local: starting Plan operation
2026-12-17T01:57:23.152Z [DEBUG] created provider logger: level=debug
2026-12-17T01:57:23.152Z [INFO]  provider: configuring client automatic mTLS
2026-12-17T01:57:23.162Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-17T01:57:23.162Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=19533
2026-12-17T01:57:23.162Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-17T01:57:23.226Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-17T01:57:23.226Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-17T01:57:23.251Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-17T01:57:23.251Z
2026-12-17T01:57:23.261Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin1026679935 network=unix timestamp=2026-12-17T01:57:23.261Z
2026-12-17T01:57:23.261Z [DEBUG] provider: using plugin: version=5
2026-12-17T01:57:24.171Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-17T01:57:24.227Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=19533
2026-12-17T01:57:24.227Z [DEBUG] provider: plugin exited
2026-12-17T01:57:24.227Z [DEBUG] Building and walking validate graph
2026-12-17T01:57:24.227Z [DEBUG] ProviderTransformer: "aws_vpc.devops_vpc_resource" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-17T01:57:24.227Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource" references: []
2026-12-17T01:57:24.227Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-17T01:57:24.228Z [DEBUG] Starting graph walk: walkValidate
2026-12-17T01:57:24.228Z [DEBUG] created provider logger: level=debug
2026-12-17T01:57:24.228Z [INFO]  provider: configuring client automatic mTLS
2026-12-17T01:57:24.231Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-17T01:57:24.231Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=19592
2026-12-17T01:57:24.231Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-17T01:57:24.290Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-17T01:57:24.290Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-17T01:57:24.331Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-17T01:57:24.331Z
2026-12-17T01:57:24.341Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin1026951328 network=unix timestamp=2026-12-17T01:57:24.341Z
2026-12-17T01:57:24.341Z [DEBUG] provider: using plugin: version=5
2026-12-17T01:57:26.119Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-17T01:57:26.130Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=19592
2026-12-17T01:57:26.130Z [DEBUG] provider: plugin exited
2026-12-17T01:57:26.130Z [INFO]  backend/local: plan calling Plan
2026-12-17T01:57:26.130Z [DEBUG] Building and walking plan graph for NormalMode
2026-12-17T01:57:26.130Z [DEBUG] ProviderTransformer: "aws_vpc.devops_vpc_resource (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-17T01:57:26.130Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource (expand)" references: []
2026-12-17T01:57:26.130Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-17T01:57:26.130Z [DEBUG] Starting graph walk: walkPlan
2026-12-17T01:57:26.131Z [DEBUG] created provider logger: level=debug
2026-12-17T01:57:26.131Z [INFO]  provider: configuring client automatic mTLS
2026-12-17T01:57:26.134Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-17T01:57:26.134Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=19650
2026-12-17T01:57:26.134Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-17T01:57:26.191Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-17T01:57:26.191Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-17T01:57:26.231Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-17T01:57:26.231Z
2026-12-17T01:57:26.240Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: network=unix address=/tmp/plugin1571181207 timestamp=2026-12-17T01:57:26.240Z
2026-12-17T01:57:26.240Z [DEBUG] provider: using plugin: version=5
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Configuring Terraform AWS Provider: @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:144 @module=aws tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Resolving credentials provider: tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_provider_addr=registry.terraform.io/hashicorp/aws timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_rpc=ConfigureProvider timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving credentials: tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws.aws-base @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc tf_rpc=ConfigureProvider timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: Retrieved credentials: tf_aws.credentials_source="SharedConfigCredentials: /home/bob/.aws/credentials" tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:39 timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc tf_rpc=ConfigureProvider timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Creating AWS SDK v1 session: @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:168 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving AWS account details: @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:183 @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=139b2ebf-29b0-2866-198f-72988d07b1bc timestamp=2026-12-17T01:57:28.034Z
2026-12-17T01:57:28.039Z [DEBUG] Resource instance state not found for node "aws_vpc.devops_vpc_resource", instance aws_vpc.devops_vpc_resource
2026-12-17T01:57:28.039Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource" references: []
2026-12-17T01:57:28.039Z [DEBUG] refresh: aws_vpc.devops_vpc_resource: no state, so not refreshing
2026-12-17T01:57:28.047Z [WARN]  Provider "registry.terraform.io/hashicorp/aws" produced an invalid plan for aws_vpc.devops_vpc_resource, but we are tolerating it because it is using the legacy plugin SDK.
    The following problems may be the cause of any confusing errors from downstream operations:
      - .instance_tenancy: planned value cty.StringVal("default") for a non-computed attribute
      - .enable_dns_support: planned value cty.True for a non-computed attribute
2026-12-17T01:57:28.048Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-17T01:57:28.059Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=19650
2026-12-17T01:57:28.059Z [DEBUG] provider: plugin exited
2026-12-17T01:57:28.059Z [DEBUG] building apply graph to check for errors
2026-12-17T01:57:28.059Z [DEBUG] Resource state not found for node "aws_vpc.devops_vpc_resource", instance aws_vpc.devops_vpc_resource
2026-12-17T01:57:28.059Z [DEBUG] ProviderTransformer: "aws_vpc.devops_vpc_resource (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-17T01:57:28.059Z [DEBUG] ProviderTransformer: "aws_vpc.devops_vpc_resource" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-17T01:57:28.059Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource (expand)" references: []
2026-12-17T01:57:28.059Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource" references: []
2026-12-17T01:57:28.059Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-17T01:57:28.059Z [INFO]  backend/local: plan operation completed
2026-12-17T01:57:28.059Z [INFO]  backend/local: writing plan output to: tfplan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_vpc.devops_vpc_resource will be created
  + resource "aws_vpc" "devops_vpc_resource" {
      + arn                                  = (known after apply)
      + cidr_block                           = "0.0.0.0/16"
      + default_network_acl_id               = (known after apply)
      + default_route_table_id               = (known after apply)
      + default_security_group_id            = (known after apply)
      + dhcp_options_id                      = (known after apply)
      + enable_dns_hostnames                 = (known after apply)
      + enable_dns_support                   = true
      + enable_network_address_usage_metrics = (known after apply)
      + id                                   = (known after apply)
      + instance_tenancy                     = "default"
      + ipv6_association_id                  = (known after apply)
      + ipv6_cidr_block                      = (known after apply)
      + ipv6_cidr_block_network_border_group = (known after apply)
      + main_route_table_id                  = (known after apply)
      + owner_id                             = (known after apply)
      + tags                                 = {
          + "Name" = "devops-vpc"
        }
      + tags_all                             = {
          + "Name" = "devops-vpc"
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Saved the plan to: tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "tfplan"

bob@iac-server ~/terraform via 💠 default ➜  ls
README.MD  main.tf  provider.tf  tfplan

```

The option -out saves the plan to a file, here named tfplan. The log shows the validation walk first, as always, and then backend/local: plan calling Plan, the plan graph walk, the provider configuration with the credentials taken from /home/bob/.aws/credentials, and the lines about no state, so not refreshing, because the VPC does not exist yet. The printed plan shows a single resource with a plus sign. The attributes set in the code appear with their values, namely cidr_block and the Name tag, and two attributes appear with values that the code did not write, namely instance_tenancy = "default" and enable_dns_support = true. All the IDs and the associated resource IDs appear as known after apply. The summary line is Plan: 1 to add, 0 to change, 0 to destroy, followed by the lines Saved the plan to: tfplan and the instruction to apply it with terraform apply "tfplan".

A warning also appears in the log.

```text
[WARN] Provider "registry.terraform.io/hashicorp/aws" produced an invalid plan for aws_vpc.devops_vpc_resource, but we are tolerating it because it is using the legacy plugin SDK.
  - .instance_tenancy: planned value cty.StringVal("default") for a non-computed attribute
  - .enable_dns_support: planned value cty.True for a non-computed attribute
```

The AWS provider is built on an older plugin framework. It fills in the defaults default and true for these two attributes, although the schema marks them as not computed, which strictly means that only the user may supply them. Terraform notices the mismatch and tolerates it for providers on the legacy SDK. It has no effect on the result, and it is a typical message that can be ignored.

The saved file can be seen in the directory listing, where tfplan appears beside main.tf and provider.tf. An attempt to inspect it with the file command failed with command not found, because the file utility is not installed on this server. A saved plan is a zip archive with a particular structure, and it contains the plan, a snapshot of the configuration, and the state it was based on. It is not meant to be read directly, and the right way to inspect it is terraform show tfplan, which prints the plan in readable form, or terraform show -json tfplan for machine processing. Because it can contain sensitive values, it must be handled like the state file.

<br>
<br>

**terraform apply with a Saved Plan**

```bash
TF_LOG=debug terraform apply tfplan
```


```bash
bob@iac-server ~/terraform via 💠 default ✖ TF_LOG=debug terraform apply tfplan
2026-12-17T01:58:19.897Z [INFO]  Terraform version: 1.11.0
2026-12-17T01:58:19.897Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-17T01:58:19.897Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-17T01:58:19.897Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-17T01:58:19.897Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-17T01:58:19.897Z [INFO]  Go runtime version: go1.23.3
2026-12-17T01:58:19.897Z [INFO]  CLI args: []string{"terraform", "apply", "tfplan"}
2026-12-17T01:58:19.897Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-17T01:58:19.897Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-17T01:58:19.898Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-17T01:58:19.898Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-17T01:58:19.898Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-17T01:58:19.898Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-17T01:58:19.898Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-17T01:58:19.898Z [INFO]  CLI command args: []string{"apply", "tfplan"}
2026-12-17T01:58:20.265Z [DEBUG] checking for provisioner in "."
2026-12-17T01:58:20.267Z [DEBUG] checking for provisioner in "/usr/bin"
2026-12-17T01:58:20.267Z [INFO]  backend/local: starting Apply operation
2026-12-17T01:58:20.269Z [DEBUG] created provider logger: level=debug
2026-12-17T01:58:20.269Z [INFO]  provider: configuring client automatic mTLS
2026-12-17T01:58:20.279Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-17T01:58:20.279Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=20840
2026-12-17T01:58:20.279Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-17T01:58:20.335Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-17T01:58:20.335Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-17T01:58:20.382Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-17T01:58:20.361Z
2026-12-17T01:58:20.386Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin3613409408 network=unix timestamp=2026-12-17T01:58:20.386Z
2026-12-17T01:58:20.386Z [DEBUG] provider: using plugin: version=5
2026-12-17T01:58:21.312Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-17T01:58:21.326Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=20840
2026-12-17T01:58:21.326Z [DEBUG] provider: plugin exited
2026-12-17T01:58:21.326Z [INFO]  backend/local: apply calling Apply
2026-12-17T01:58:21.326Z [DEBUG] Building and walking apply graph for NormalMode plan
2026-12-17T01:58:21.326Z [DEBUG] Resource state not found for node "aws_vpc.devops_vpc_resource", instance aws_vpc.devops_vpc_resource
2026-12-17T01:58:21.326Z [DEBUG] ProviderTransformer: "aws_vpc.devops_vpc_resource (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-17T01:58:21.326Z [DEBUG] ProviderTransformer: "aws_vpc.devops_vpc_resource" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-17T01:58:21.327Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource (expand)" references: []
2026-12-17T01:58:21.327Z [DEBUG] ReferenceTransformer: "aws_vpc.devops_vpc_resource" references: []
2026-12-17T01:58:21.327Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-17T01:58:21.327Z [DEBUG] Starting graph walk: walkApply
2026-12-17T01:58:21.327Z [DEBUG] created provider logger: level=debug
2026-12-17T01:58:21.327Z [INFO]  provider: configuring client automatic mTLS
2026-12-17T01:58:21.331Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-17T01:58:21.331Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=20897
2026-12-17T01:58:21.331Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-17T01:58:21.390Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-17T01:58:21.390Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-17T01:58:21.416Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-17T01:58:21.416Z
2026-12-17T01:58:21.426Z [DEBUG] provider: using plugin: version=5
2026-12-17T01:58:21.426Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin1132108914 network=unix timestamp=2026-12-17T01:58:21.426Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Configuring Terraform AWS Provider: tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:144 @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider timestamp=2026-12-17T01:58:23.187Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Resolving credentials provider: @module=aws.aws-base tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving credentials: @module=aws.aws-base tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.188Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: Retrieved credentials: tf_aws.credentials_source="SharedConfigCredentials: /home/bob/.aws/credentials" tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:39 @module=aws.aws-base tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: tf_rpc=ConfigureProvider @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Creating AWS SDK v1 session: @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:168 tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 @module=aws tf_rpc=ConfigureProvider timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.188Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving AWS account details: @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:183 tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=62141cd2-4164-fae7-5d1e-8119dc7f66d3 tf_rpc=ConfigureProvider timestamp=2026-12-17T01:58:23.188Z
2026-12-17T01:58:23.216Z [WARN]  Provider "registry.terraform.io/hashicorp/aws" produced an invalid plan for aws_vpc.devops_vpc_resource, but we are tolerating it because it is using the legacy plugin SDK.
    The following problems may be the cause of any confusing errors from downstream operations:
      - .enable_dns_support: planned value cty.True for a non-computed attribute
      - .instance_tenancy: planned value cty.StringVal("default") for a non-computed attribute
aws_vpc.devops_vpc_resource: Creating...
2026-12-17T01:58:23.216Z [INFO]  Starting apply for aws_vpc.devops_vpc_resource
2026-12-17T01:58:23.216Z [DEBUG] aws_vpc.devops_vpc_resource: applying the planned Create change
2026-12-17T01:58:23.217Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] Waiting for state to become: [success]
2026-12-17T01:58:23.217Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: @module=aws rpc.system=aws-api @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 aws.region=us-east-1 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_rpc=ApplyResourceChange rpc.method=CreateVpc tf_mux_provider="*schema.GRPCProviderServer" tf_aws.sdk=aws-sdk-go-v2 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_resource_type=aws_vpc rpc.service=EC2 tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" timestamp=2026-12-17T01:58:23.217Z
2026-12-17T01:58:23.218Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: @module=aws http.request.header.content_type=application/x-www-form-urlencoded http.request.header.x_amz_date=20261217T015823Z tf_provider_addr=registry.terraform.io/hashicorp/aws tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" http.request.header.amz_sdk_request="attempt=1; max=25" tf_resource_type=aws_vpc aws.region=us-east-1 tf_rpc=ApplyResourceChange tf_aws.signing_region="" http.request_content_length=228 net.peer.name=aws rpc.system=aws-api http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/n" net.peer.port=4566 rpc.service=EC2 rpc.method=CreateVpc tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.method=POST
  http.request.body=
  | Action=CreateVpc&AmazonProvidedIpv6CidrBlock=false&CidrBlock=0.0.0.0%2F16&InstanceTenancy=default&TagSpecification.1.ResourceType=vpc&TagSpecification.1.Tag.1.Key=Name&TagSpecification.1.Tag.1.Value=devops-vpc&Version=2016-11-15
   http.request.header.amz_sdk_invocation_id=01a9b8fe-b7ce-4631-8f3a-b59cca813843 http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" http.url=http://aws:4566/ timestamp=2026-12-17T01:58:23.217Z
2026-12-17T01:58:24.023Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response.header.content_type=text/xml http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_amzn_requestid=8f7eabaf-1b73-42a5-8009-501079eefb4d http.response_content_length=747 rpc.system=aws-api tf_aws.signing_region="" aws.region=us-east-1 http.response.header.date="Thu, 17 Dec 2026 01:58:23 GMT" http.response.header.x_localstack=true http.status_code=200 tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.duration=806 rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_resource_type=aws_vpc @module=aws
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <CreateVpcResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><vpc><ownerId>000000000000</ownerId><instanceTenancy>default</instanceTenancy><ipv6CidrBlockAssociationSet /><cidrBlockAssociationSet><item><associationId>vpc-cidr-assoc-a368162621cb99358</associationId><cidrBlock>0.0.0.0/16</cidrBlock><cidrBlockState><state>associated</state></cidrBlockState></item></cidrBlockAssociationSet><isDefault>false</isDefault><tagSet><item><key>Name</key><value>devops-vpc</value></item></tagSet><vpcId>vpc-b1509fcfb3d173ab8</vpcId><state>available</state><cidrBlock>0.0.0.0/16</cidrBlock><dhcpOptionsId>default</dhcpOptionsId></vpc><requestId>8f7eabaf-1b73-42a5-8009-501079eefb4d</requestId></CreateVpcResponse>
   rpc.method=CreateVpc tf_rpc=ApplyResourceChange timestamp=2026-12-17T01:58:24.023Z
2026-12-17T01:58:24.024Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] Waiting for state to become: [available]
2026-12-17T01:58:24.024Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 aws.region=us-east-1 tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc rpc.system=aws-api tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" rpc.method=DescribeVpcs rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_rpc=ApplyResourceChange @module=aws timestamp=2026-12-17T01:58:24.024Z
2026-12-17T01:58:24.024Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: http.url=http://aws:4566/ rpc.system=aws-api tf_mux_provider="*schema.GRPCProviderServer"
  http.request.body=
  | Action=DescribeVpcs&Version=2016-11-15&VpcId.1=vpc-b1509fcfb3d173ab8
   http.request.header.amz_sdk_invocation_id=b3cf7fc6-e5f2-4916-9fb4-3cf03e57442f http.request_content_length=68 rpc.service=EC2 tf_aws.signing_region="" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba aws.region=us-east-1 http.request.header.content_type=application/x-www-form-urlencoded http.request.header.x_amz_date=20261217T015824Z net.peer.name=aws @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/C,n" @module=aws http.method=POST http.request.header.amz_sdk_request="attempt=1; max=25" rpc.method=DescribeVpcs tf_rpc=ApplyResourceChange tf_aws.sdk=aws-sdk-go-v2 tf_resource_type=aws_vpc net.peer.port=4566 timestamp=2026-12-17T01:58:24.024Z
2026-12-17T01:58:24.027Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response_content_length=772
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeVpcsResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><vpcSet><item><ownerId>000000000000</ownerId><instanceTenancy>default</instanceTenancy><ipv6CidrBlockAssociationSet /><cidrBlockAssociationSet><item><associationId>vpc-cidr-assoc-a368162621cb99358</associationId><cidrBlock>0.0.0.0/16</cidrBlock><cidrBlockState><state>associated</state></cidrBlockState></item></cidrBlockAssociationSet><isDefault>false</isDefault><tagSet><item><key>Name</key><value>devops-vpc</value></item></tagSet><vpcId>vpc-b1509fcfb3d173ab8</vpcId><state>available</state><cidrBlock>0.0.0.0/16</cidrBlock><dhcpOptionsId>default</dhcpOptionsId></item></vpcSet><requestId>75b908b3-9630-4199-885c-ef330546fdbb</requestId></DescribeVpcsResponse>
   http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_amzn_requestid=75b908b3-9630-4199-885c-ef330546fdbb http.status_code=200 rpc.system=aws-api tf_provider_addr=registry.terraform.io/hashicorp/aws tf_resource_type=aws_vpc http.duration=2 http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" rpc.method=DescribeVpcs rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 tf_aws.signing_region="" @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.response.header.content_type=text/xml http.response.header.x_localstack=true aws.region=us-east-1 tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_rpc=ApplyResourceChange @module=aws timestamp=2026-12-17T01:58:24.027Z
2026-12-17T01:58:24.027Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] Waiting for state to become: [success]
2026-12-17T01:58:24.027Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 @module=aws rpc.method=DescribeVpcs tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ApplyResourceChange rpc.service=EC2 tf_resource_type=aws_vpc tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba aws.region=us-east-1 rpc.system=aws-api tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" timestamp=2026-12-17T01:58:24.027Z
2026-12-17T01:58:24.027Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc http.url=http://aws:4566/ @module=aws
  http.request.body=
  | Action=DescribeVpcs&Version=2016-11-15&VpcId.1=vpc-b1509fcfb3d173ab8
   net.peer.name=aws rpc.service=EC2 tf_rpc=ApplyResourceChange http.request_content_length=68 http.request.header.x_amz_date=20261217T015824Z http.request.header.content_type=application/x-www-form-urlencoded rpc.system=aws-api tf_aws.sdk=aws-sdk-go-v2 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba http.request.header.amz_sdk_request="attempt=1; max=25" http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" rpc.method=DescribeVpcs tf_aws.signing_region="" tf_provider_addr=registry.terraform.io/hashicorp/aws http.request.header.amz_sdk_invocation_id=8e0386fe-9a75-49d6-be75-f39a9ad9b62f aws.region=us-east-1 http.method=POST http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/C,n" net.peer.port=4566 @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 timestamp=2026-12-17T01:58:24.027Z
2026-12-17T01:58:24.029Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.response.header.server=TwistedWeb/24.3.0 rpc.method=DescribeVpcs rpc.service=EC2 @module=aws
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeVpcsResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><vpcSet><item><ownerId>000000000000</ownerId><instanceTenancy>default</instanceTenancy><ipv6CidrBlockAssociationSet /><cidrBlockAssociationSet><item><associationId>vpc-cidr-assoc-a368162621cb99358</associationId><cidrBlock>0.0.0.0/16</cidrBlock><cidrBlockState><state>associated</state></cidrBlockState></item></cidrBlockAssociationSet><isDefault>false</isDefault><tagSet><item><key>Name</key><value>devops-vpc</value></item></tagSet><vpcId>vpc-b1509fcfb3d173ab8</vpcId><state>available</state><cidrBlock>0.0.0.0/16</cidrBlock><dhcpOptionsId>default</dhcpOptionsId></item></vpcSet><requestId>75b421f5-9fed-4dd7-9e12-7b4e57765cfe</requestId></DescribeVpcsResponse>
   http.response.header.content_type=text/xml http.response.header.x_amzn_requestid=75b421f5-9fed-4dd7-9e12-7b4e57765cfe http.response.header.x_localstack=true http.status_code=200 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 aws.region=us-east-1 http.duration=1 tf_resource_type=aws_vpc tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ApplyResourceChange http.response_content_length=772 rpc.system=aws-api tf_aws.sdk=aws-sdk-go-v2 tf_aws.signing_region="" tf_mux_provider="*schema.GRPCProviderServer" timestamp=2026-12-17T01:58:24.029Z
2026-12-17T01:58:24.029Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] Waiting for state to become: [success]
2026-12-17T01:58:24.030Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: aws.region=us-east-1 rpc.system=aws-api tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ApplyResourceChange tf_provider_addr=registry.terraform.io/hashicorp/aws tf_resource_type=aws_vpc @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 rpc.service=EC2 tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" tf_aws.sdk=aws-sdk-go-v2 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba @module=aws rpc.method=DescribeVpcAttribute timestamp=2026-12-17T01:58:24.030Z
2026-12-17T01:58:24.030Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: http.request.header.content_type=application/x-www-form-urlencoded net.peer.name=aws net.peer.port=4566 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.method=POST http.request_content_length=103 tf_aws.sdk=aws-sdk-go-v2 http.request.header.amz_sdk_invocation_id=917a02ef-a1fc-46ce-a46f-5256bcb71f78 http.request.header.x_amz_date=20261217T015824Z rpc.service=EC2 aws.region=us-east-1 http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" tf_mux_provider="*schema.GRPCProviderServer" @module=aws http.url=http://aws:4566/
  http.request.body=
  | Action=DescribeVpcAttribute&Attribute=enableDnsHostnames&Version=2016-11-15&VpcId=vpc-b1509fcfb3d173ab8
   http.request.header.amz_sdk_request="attempt=1; max=25" tf_aws.signing_region="" rpc.method=DescribeVpcAttribute tf_rpc=ApplyResourceChange http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/n" rpc.system=aws-api tf_resource_type=aws_vpc timestamp=2026-12-17T01:58:24.030Z
2026-12-17T01:58:24.032Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response_content_length=304 tf_provider_addr=registry.terraform.io/hashicorp/aws aws.region=us-east-1 http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.response.header.x_localstack=true rpc.service=EC2 tf_aws.signing_region="" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeVpcAttributeResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><enableDnsHostnames><value>false</value></enableDnsHostnames><vpcId>vpc-b1509fcfb3d173ab8</vpcId><requestId>102ab5c3-0c93-4d93-9d6a-b075406d1006</requestId></DescribeVpcAttributeResponse>
   http.response.header.content_type=text/xml http.status_code=200 tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.duration=1 @module=aws http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_amzn_requestid=102ab5c3-0c93-4d93-9d6a-b075406d1006 rpc.method=DescribeVpcAttribute rpc.system=aws-api tf_rpc=ApplyResourceChange timestamp=2026-12-17T01:58:24.032Z
2026-12-17T01:58:24.032Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] Waiting for state to become: [success]
2026-12-17T01:58:24.032Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: rpc.system=aws-api tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc rpc.method=DescribeVpcAttribute tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 tf_aws.sdk=aws-sdk-go-v2 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba @module=aws aws.region=us-east-1 rpc.service=EC2 timestamp=2026-12-17T01:58:24.032Z
2026-12-17T01:58:24.032Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.request.header.amz_sdk_invocation_id=25677e70-d653-403d-b467-51010dbac243 http.request.header.x_amz_date=20261217T015824Z tf_resource_type=aws_vpc http.method=POST rpc.service=EC2 rpc.system=aws-api tf_aws.sdk=aws-sdk-go-v2 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba @module=aws aws.region=us-east-1 rpc.method=DescribeVpcAttribute http.request_content_length=101 http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/n" net.peer.port=4566 tf_provider_addr=registry.terraform.io/hashicorp/aws http.request.header.content_type=application/x-www-form-urlencoded net.peer.name=aws tf_mux_provider="*schema.GRPCProviderServer"
  http.request.body=
  | Action=DescribeVpcAttribute&Attribute=enableDnsSupport&Version=2016-11-15&VpcId=vpc-b1509fcfb3d173ab8
   http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" http.url=http://aws:4566/ tf_aws.signing_region="" http.request.header.amz_sdk_request="attempt=1; max=25" tf_rpc=ApplyResourceChange timestamp=2026-12-17T01:58:24.032Z
2026-12-17T01:58:24.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: aws.region=us-east-1 http.response.header.server=TwistedWeb/24.3.0 http.response_content_length=299 tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws http.duration=1 rpc.method=DescribeVpcAttribute rpc.system=aws-api tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeVpcAttributeResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><enableDnsSupport><value>true</value></enableDnsSupport><vpcId>vpc-b1509fcfb3d173ab8</vpcId><requestId>55cc6939-0e1a-4b58-89bc-80a8b3377ca6</requestId></DescribeVpcAttributeResponse>
   http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.response.header.x_amzn_requestid=55cc6939-0e1a-4b58-89bc-80a8b3377ca6 http.response.header.x_localstack=true http.status_code=200 tf_aws.signing_region="" @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 tf_rpc=ApplyResourceChange http.response.header.content_type=text/xml timestamp=2026-12-17T01:58:24.034Z
2026-12-17T01:58:24.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] Waiting for state to become: [success]
2026-12-17T01:58:24.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: aws.region=us-east-1 tf_aws.sdk=aws-sdk-go-v2 rpc.system=aws-api tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 @module=aws tf_mux_provider="*schema.GRPCProviderServer" rpc.method=DescribeVpcAttribute rpc.service=EC2 tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_resource_type=aws_vpc timestamp=2026-12-17T01:58:24.034Z
2026-12-17T01:58:24.034Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: rpc.service=EC2 tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.request.header.x_amz_date=20261217T015824Z http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/n" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" http.url=http://aws:4566/ aws.region=us-east-1 http.request_content_length=117 net.peer.name=aws rpc.system=aws-api http.request.header.amz_sdk_request="attempt=1; max=25" net.peer.port=4566 tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc http.method=POST http.request.header.amz_sdk_invocation_id=444e6518-4550-4899-90c3-b5f445a45430 @module=aws rpc.method=DescribeVpcAttribute tf_aws.sdk=aws-sdk-go-v2 tf_rpc=ApplyResourceChange
  http.request.body=
  | Action=DescribeVpcAttribute&Attribute=enableNetworkAddressUsageMetrics&Version=2016-11-15&VpcId=vpc-b1509fcfb3d173ab8
   http.request.header.content_type=application/x-www-form-urlencoded tf_aws.signing_region="" timestamp=2026-12-17T01:58:24.034Z
2026-12-17T01:58:24.036Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response.header.content_type=text/xml rpc.method=DescribeVpcAttribute rpc.service=EC2 tf_aws.signing_region="" http.response.header.x_localstack=true tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer"
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeVpcAttributeResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><enableNetworkAddressUsageMetrics><value>false</value></enableNetworkAddressUsageMetrics><vpcId>vpc-b1509fcfb3d173ab8</vpcId><requestId>0edf0467-b3a5-4158-b67c-d4f4655d40e7</requestId></DescribeVpcAttributeResponse>
   http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_amzn_requestid=0edf0467-b3a5-4158-b67c-d4f4655d40e7 rpc.system=aws-api tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_rpc=ApplyResourceChange aws.region=us-east-1 http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.status_code=200 http.response_content_length=332 tf_resource_type=aws_vpc @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 @module=aws http.duration=1 timestamp=2026-12-17T01:58:24.036Z
2026-12-17T01:58:24.036Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: rpc.system=aws-api tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 @module=aws aws.region=us-east-1 rpc.method=DescribeNetworkAcls tf_resource_type=aws_vpc rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" tf_mux_provider="*schema.GRPCProviderServer" timestamp=2026-12-17T01:58:24.036Z
2026-12-17T01:58:24.037Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: http.request.header.content_type=application/x-www-form-urlencoded http.method=POST net.peer.port=4566 http.request_content_length=149 tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_resource_type=aws_vpc tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 aws.region=us-east-1 http.request.header.amz_sdk_invocation_id=9e23275e-7e53-44e8-850e-f1b07b2d2801 net.peer.name=aws tf_mux_provider="*schema.GRPCProviderServer"
  http.request.body=
  | Action=DescribeNetworkAcls&Filter.1.Name=default&Filter.1.Value.1=true&Filter.2.Name=vpc-id&Filter.2.Value.1=vpc-b1509fcfb3d173ab8&Version=2016-11-15
   http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/C,n" http.request.header.x_amz_date=20261217T015824Z http.url=http://aws:4566/ rpc.service=EC2 rpc.method=DescribeNetworkAcls tf_aws.signing_region="" tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws http.request.header.amz_sdk_request="attempt=1; max=25" http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" rpc.system=aws-api tf_aws.sdk=aws-sdk-go-v2 timestamp=2026-12-17T01:58:24.036Z
2026-12-17T01:58:24.043Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.response.header.x_amzn_requestid=a843b33e-d65c-4420-8da6-b833454c36c9 http.status_code=200 rpc.system=aws-api tf_aws.sdk=aws-sdk-go-v2 aws.region=us-east-1 http.duration=6 tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_resource_type=aws_vpc @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeNetworkAclsResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><networkAclSet><item><associationSet /><entrySet><item><cidrBlock>0.0.0.0/0</cidrBlock><egress>true</egress><protocol>-1</protocol><ruleAction>allow</ruleAction><ruleNumber>100</ruleNumber></item><item><cidrBlock>0.0.0.0/0</cidrBlock><egress>true</egress><protocol>-1</protocol><ruleAction>deny</ruleAction><ruleNumber>32767</ruleNumber></item><item><cidrBlock>0.0.0.0/0</cidrBlock><egress>false</egress><protocol>-1</protocol><ruleAction>allow</ruleAction><ruleNumber>100</ruleNumber></item><item><cidrBlock>0.0.0.0/0</cidrBlock><egress>false</egress><protocol>-1</protocol><ruleAction>deny</ruleAction><ruleNumber>32767</ruleNumber></item></entrySet><default>true</default><networkAclId>acl-6bff18c9cafceffe4</networkAclId><tagSet /><vpcId>vpc-b1509fcfb3d173ab8</vpcId><ownerId>000000000000</ownerId></item></networkAclSet><requestId>a843b33e-d65c-4420-8da6-b833454c36c9</requestId></DescribeNetworkAclsResponse>
   http.response.header.content_type=text/xml http.response.header.server=TwistedWeb/24.3.0 rpc.method=DescribeNetworkAcls tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws http.response_content_length=1030 rpc.service=EC2 tf_aws.signing_region="" tf_rpc=ApplyResourceChange http.response.header.x_localstack=true timestamp=2026-12-17T01:58:24.043Z
2026-12-17T01:58:24.044Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: @module=aws tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc tf_rpc=ApplyResourceChange aws.region=us-east-1 tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" rpc.method=DescribeRouteTables rpc.service=EC2 rpc.system=aws-api tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba timestamp=2026-12-17T01:58:24.044Z
2026-12-17T01:58:24.044Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: tf_aws.signing_region="" aws.region=us-east-1 http.request.header.amz_sdk_invocation_id=54006382-cecb-4435-bb60-92884cc06579 http.request.header.x_amz_date=20261217T015824Z http.url=http://aws:4566/ rpc.system=aws-api rpc.service=EC2 http.method=POST http.request.header.amz_sdk_request="attempt=1; max=25" tf_aws.sdk=aws-sdk-go-v2 http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" tf_mux_provider="*schema.GRPCProviderServer" net.peer.port=4566 rpc.method=DescribeRouteTables @module=aws http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/C,n" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_provider_addr=registry.terraform.io/hashicorp/aws tf_resource_type=aws_vpc tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45
  http.request.body=
  | Action=DescribeRouteTables&Filter.1.Name=association.main&Filter.1.Value.1=true&Filter.2.Name=vpc-id&Filter.2.Value.1=vpc-b1509fcfb3d173ab8&Version=2016-11-15
   http.request.header.content_type=application/x-www-form-urlencoded http.request_content_length=158 net.peer.name=aws timestamp=2026-12-17T01:58:24.044Z
2026-12-17T01:58:24.076Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.status_code=200 rpc.system=aws-api tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 aws.region=us-east-1 http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.response.header.x_amzn_requestid=b764a0ec-767a-4f66-a484-f66ae359d951 http.response.header.x_localstack=true rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 http.response.header.content_type=text/xml tf_aws.signing_region="" tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws http.duration=32
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeRouteTablesResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><routeTableSet><item><associationSet><item><main>true</main><routeTableAssociationId>rtbassoc-9e6e11a647b395ea1</routeTableAssociationId><routeTableId>rtb-59de47091d5d5f064</routeTableId><associationState><state>associated</state></associationState></item></associationSet><routeTableId>rtb-59de47091d5d5f064</routeTableId><routeSet><item><destinationCidrBlock>0.0.0.0/16</destinationCidrBlock><gatewayId>local</gatewayId><origin>CreateRouteTable</origin><state>active</state></item></routeSet><tagSet /><vpcId>vpc-b1509fcfb3d173ab8</vpcId><ownerId>000000000000</ownerId></item></routeTableSet><requestId>b764a0ec-767a-4f66-a484-f66ae359d951</requestId></DescribeRouteTablesResponse>
   http.response.header.server=TwistedWeb/24.3.0 http.response_content_length=799 rpc.method=DescribeRouteTables tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc timestamp=2026-12-17T01:58:24.076Z
2026-12-17T01:58:24.076Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_vpc rpc.system=aws-api @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 rpc.service=EC2 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba tf_rpc=ApplyResourceChange @module=aws aws.region=us-east-1 rpc.method=DescribeSecurityGroups tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" timestamp=2026-12-17T01:58:24.076Z
2026-12-17T01:58:24.077Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: rpc.service=EC2 tf_aws.sdk=aws-sdk-go-v2 tf_mux_provider="*schema.GRPCProviderServer" http.request.header.amz_sdk_request="attempt=1; max=25" http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261217/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws aws.region=us-east-1 rpc.system=aws-api http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/C,n" tf_aws.signing_region="" tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba http.method=POST http.request.header.amz_sdk_invocation_id=23eb9841-5239-4016-8f7e-5edbaa109242 http.request.header.content_type=application/x-www-form-urlencoded
  http.request.body=
  | Action=DescribeSecurityGroups&Filter.1.Name=group-name&Filter.1.Value.1=default&Filter.2.Name=vpc-id&Filter.2.Value.1=vpc-b1509fcfb3d173ab8&Version=2016-11-15
   rpc.method=DescribeSecurityGroups tf_rpc=ApplyResourceChange http.request.header.x_amz_date=20261217T015824Z http.url=http://aws:4566/ tf_resource_type=aws_vpc net.peer.name=aws net.peer.port=4566 @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.request_content_length=158 timestamp=2026-12-17T01:58:24.077Z
2026-12-17T01:58:24.080Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: http.response.header.content_type=text/xml http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_amzn_requestid=c30235ce-888d-4bd2-b34f-5ab626344f7c http.status_code=200 rpc.service=EC2 rpc.system=aws-api
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeSecurityGroupsResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><securityGroupInfo><item><groupId>sg-b118fb8f22730d7f4</groupId><ipPermissionsEgress><item><ipProtocol>-1</ipProtocol><groups /><ipRanges><item><cidrIp>0.0.0.0/0</cidrIp></item></ipRanges><ipv6Ranges /><prefixListIds /></item></ipPermissionsEgress><tagSet /><vpcId>vpc-b1509fcfb3d173ab8</vpcId><securityGroupArn>arn:aws:ec2:us-east-1:000000000000:security-group/sg-b118fb8f22730d7f4</securityGroupArn><ownerId>000000000000</ownerId><groupName>default</groupName><groupDescription>default VPC security group</groupDescription><ipPermissions /></item></securityGroupInfo><requestId>c30235ce-888d-4bd2-b34f-5ab626344f7c</requestId></DescribeSecurityGroupsResponse>
   http.response.header.date="Thu, 17 Dec 2026 01:58:24 GMT" http.response.header.x_localstack=true rpc.method=DescribeSecurityGroups tf_aws.sdk=aws-sdk-go-v2 tf_aws.signing_region="" @module=aws tf_req_id=a23bb101-3ddc-11e6-ef50-fc64385485ba http.duration=2 http.response_content_length=780 tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_resource_type=aws_vpc tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 aws.region=us-east-1 timestamp=2026-12-17T01:58:24.080Z
2026-12-17T01:58:24.080Z [WARN]  Provider "provider[\"registry.terraform.io/hashicorp/aws\"]" produced an unexpected new value for aws_vpc.devops_vpc_resource, but we are tolerating it because it is using the legacy plugin SDK.
    The following problems may be the cause of any confusing errors from downstream operations:
      - .assign_generated_ipv6_cidr_block: was null, but now cty.False
      - .ipv6_ipam_pool_id: was null, but now cty.StringVal("")
      - .ipv6_netmask_length: was null, but now cty.NumberIntVal(0)
aws_vpc.devops_vpc_resource: Creation complete after 1s [id=vpc-b1509fcfb3d173ab8]
2026-12-17T01:58:24.081Z [DEBUG] State storage *statemgr.Filesystem declined to persist a state snapshot
2026-12-17T01:58:24.081Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-17T01:58:24.092Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=20897
2026-12-17T01:58:24.092Z [DEBUG] provider: plugin exited

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

```

When a plan file is given, Terraform applies exactly that plan. It does not compute a new one and it does not ask for confirmation, since the review is considered done at the time the plan was made. This is the safest workflow in teams and automated pipelines, because what was reviewed is what runs. If the real world or the code changed after the plan was saved, Terraform refuses the stale plan with an error. The command log shows backend/local: starting Apply operation, then apply calling Apply, then the graph walk named walkApply, and the line aws_vpc.devops_vpc_resource: Creating....

The log then shows the real API conversation, which explains what a single resource block does. The first call is CreateVpc, with a body that contains Action=CreateVpc, the CIDR in URL-encoded form as CidrBlock=0.0.0.0%2F16, where %2F is an encoded slash, InstanceTenancy=default, AmazonProvidedIpv6CidrBlock=false, and a tag specification that sets the Name tag. The answer has status 200 and an XML body with the new vpcId, the state, the CIDR association, and the tags. The provider then waits for the VPC to become available, using DescribeVpcs until the state is available, which is the log line Waiting for state to become: [available].

Afterwards, the provider reads the settings that Terraform needs for its record. It calls DescribeVpcAttribute three times, for enableDnsHostnames, which is false, enableDnsSupport, which is true, and enableNetworkAddressUsageMetrics, which is false. These defaults are the reason the plan showed enable_dns_support as true and enable_dns_hostnames as known after apply. Then it looks up three objects that AWS created together with the VPC. The call DescribeNetworkAcls, filtered on default and vpc-id, finds the default network ACL, whose entries are an allow-all rule numbered 100 and a final deny rule numbered 32767 in each direction, which is the usual default of allowing everything. The call DescribeRouteTables, filtered on association.main, finds the main route table, which has exactly one route, the local route for the VPC's own CIDR, sending traffic inside the VPC to the target local. The call DescribeSecurityGroups, filtered on the group name default, finds the default security group. These are the values for the computed attributes default_network_acl_id, main_route_table_id, and default_security_group_id. This is an important fact to remember, that every new VPC comes with a default network ACL, a main route table, and a default security group, and Terraform records their IDs without managing them as separate resources.

A second warning appears after creation.

```text
[WARN] Provider ... produced an unexpected new value for aws_vpc.devops_vpc_resource, but we are tolerating it because it is using the legacy plugin SDK.
  - .assign_generated_ipv6_cidr_block: was null, but now cty.False
  - .ipv6_ipam_pool_id: was null, but now cty.StringVal("")
  - .ipv6_netmask_length: was null, but now cty.NumberIntVal(0)
```

These optional attributes were not set in the code, and the provider filled them with empty defaults afterwards. It is another legacy SDK quirk and is harmless. The final line is Creation complete after 1s [id=vpc-b1509fcfb3d173ab8] and Apply complete! Resources: 1 added, 0 changed, 0 destroyed. The id of a VPC is its VPC ID, which begins with vpc-.

<br>
<br>

**Verification**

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
                    "AssociationId": "vpc-cidr-assoc-90de5245c76acadb1",
                    "CidrBlock": "172.31.0.0/16",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": true,
            "Tags": [],
            "VpcId": "vpc-6b4c3a2c48f2abc29",
            "State": "available",
            "CidrBlock": "172.31.0.0/16",
            "DhcpOptionsId": "default"
        },
        {
            "OwnerId": "000000000000",
            "InstanceTenancy": "default",
            "Ipv6CidrBlockAssociationSet": [],
            "CidrBlockAssociationSet": [
                {
                    "AssociationId": "vpc-cidr-assoc-a368162621cb99358",
                    "CidrBlock": "0.0.0.0/16",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": false,
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "devops-vpc"
                }
            ],
            "VpcId": "vpc-b1509fcfb3d173ab8",
            "State": "available",
            "CidrBlock": "0.0.0.0/16",
            "DhcpOptionsId": "default"
        }
    ]
}
```

The output lists two VPCs. The first has CidrBlock 172.31.0.0/16 and IsDefault true, which is the default VPC that exists in every region. The second is the new one, with IsDefault false, the Name tag, the VpcId from the apply, State available, and the DHCP options value default. Its CIDR association shows the block that was written in the code. A filter selects only the new VPC.

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=datacenter-vpc" \
  --query "Vpcs[].[VpcId,CidrBlock,State]" --output table
```

A second run of terraform plan should report No changes. Your infrastructure matches the configuration, which confirms that the code, the state, and the simulated AWS agree.

<br>
<br>

**Extra Practical Points Worth Remembering**

The first point is that a new VPC is still empty and cannot reach the internet. It has no subnets, no internet gateway, and no route to the outside. Its main route table contains only the local route, as the log showed. To build something useful, the next resources are aws_subnet for slices of the address range placed in availability zones, aws_internet_gateway attached to the VPC, and aws_route_table with a route to 0.0.0.0/0 through the gateway, associated with the subnets that should be public. Here, 0.0.0.0/0 finally appears in its proper role, as the destination of the default route and not as a network range. The commands aws ec2 describe-subnets --filters Name=vpc-id,Values=<vpc-id> confirms that a new VPC has no subnets.

The second point is the correct way to choose a CIDR block in practice. The block must fit with every other network that may ever be connected, because two VPCs with overlapping ranges cannot be peered or joined through a transit gateway or a VPN, and a VPC that overlaps the office network cannot be reached from it. A company usually keeps a central register of who uses which block. A /16 is comfortable for a first VPC and leaves room for many subnets, for example sixteen subnets of /20, and the block cannot be changed afterwards, although secondary blocks can be added. Python can check candidates quickly.

```bash
python3 -c "
import ipaddress
n = ipaddress.ip_network('10.0.0.0/16')
print(n.num_addresses, n.is_private, n.network_address, n.broadcast_address)
print(ipaddress.ip_network('0.0.0.0/16').is_private)
"
```

The first line prints 65536 and True for the proper block, and the second line prints False for the block that was used in the failed example, which shows why it is not a private range. The same module tells whether two blocks overlap, with the overlaps method.

The third point is variables, which make the code reusable. The CIDR and the name can be moved out of the resource.

```bash
variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"

  validation {
    condition     = can(cidrnetmask(var.vpc_cidr)) && tonumber(split("/", var.vpc_cidr)[1]) >= 16 && tonumber(split("/", var.vpc_cidr)[1]) <= 28
    error_message = "The VPC CIDR must be a valid block between /16 and /28."
  }
}

resource "aws_vpc" "datacenter_vpc_resource" {
  cidr_block = var.vpc_cidr
  tags = { Name = "datacenter-vpc" }
}
```

A validation block checks the value as soon as Terraform reads it, which gives the same kind of early error as the provider's check, but with a message written by the author. The function cidrnetmask returns an error for an invalid CIDR, and can turns that error into false, so the condition fails cleanly. Another useful function is cidrsubnet, which slices a block into smaller ones, for example cidrsubnet("10.0.0.0/16", 8, 1) gives 10.0.1.0/24, and it is the standard way to compute subnet ranges in code. An output block can expose the new VPC ID after apply.

```bash
output "vpc_id" {
  value = aws_vpc.datacenter_vpc_resource.id
}
```

The command terraform output vpc_id prints it again at any time.

The fourth point is DNS. The VPC has DNS resolution on, but DNS hostnames off by default for a VPC created this way, as the log showed. Instances in such a VPC get a public DNS name only if enable_dns_hostnames is set to true, and many services, such as private endpoints and the Elastic File System, require both settings. It is therefore common to write enable_dns_hostnames = true in the resource.

The fifth point is about the state file. After apply, terraform.tfstate holds the VPC and its attributes, including the IDs of the default network ACL, route table, and security group. The commands terraform state list and terraform state show aws_vpc.devops_vpc_resource display them. A change of cidr_block on an existing VPC forces destruction and recreation, shown as -/+ in the plan, and since a VPC cannot be deleted while it still contains subnets, instances, or gateways, such a change in a real environment is a serious operation and should be avoided by planning the block well at the start.

The sixth point is cleanup. The command terraform destroy removes the VPC. It fails with a DependencyViolation error if anything, such as a subnet or a network interface, still exists inside it, so dependent resources must be removed first, which Terraform does automatically when they are all managed in the same configuration. Cleaning up test resources promptly is a good habit even in a simulated environment, and on real AWS, a VPC itself costs nothing, while some of its parts, such as NAT gateways and public IP addresses, do.

The seventh point is a note on the task statement. Where the example solution begins with its own provider "aws" block, that is correct only in an empty directory. In this lab provider.tf already supplies it with the LocalStack endpoints, so the block must not be repeated. Also, the sample answer in the original notes claims that a VPC cannot communicate with the internet by default and that an invalid CIDR is rejected by the AWS API during plan or apply. The first statement is correct, and the second needs a refinement, because the format and the allowed prefix length range are checked earlier, by the provider during validate and plan, and only semantic problems are left to the AWS API.

<br>
<br>

**Key Outcome**

At the end of this task, a VPC exists in us-east-1 with its CIDR block and Name tag, created from one resource block through a saved and then applied plan. Several lessons came with it. A CIDR block for a VPC must be between /16 and /28, and 0.0.0.0/0 is the whole internet and never a network range. The provider's own checks run at validate time and need no AWS call, but they check only the shape of a value, which is why 0.0.0.0/16 passed validation and still was a wrong choice that real AWS would reject, and 10.0.0.0/16 is the correct kind of value. A plan saved with -out and applied by file name runs exactly what was reviewed, with no confirmation prompt. And a new VPC arrives with a default network ACL, main route table, and default security group, but it still has no subnets and no route to the internet, which are the next building blocks.
