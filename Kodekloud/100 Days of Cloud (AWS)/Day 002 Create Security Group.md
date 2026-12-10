**AWS Day 02: Creating a Security Group for Controlled Network Access**

This is the second foundational step in working with AWS infrastructure, and it is about creating a Security Group. A Security Group defines which network traffic is allowed to reach an EC2 instance and which traffic is allowed to leave it. Unlike a traditional firewall configured on the server itself, a Security Group works at the AWS networking layer, so the traffic is checked before it ever reaches the operating system of the instance.

The goal of this task is to create a Security Group named nautilus-sg in the default VPC of the us-east-1 region, allowing web traffic over HTTP and administrative access over SSH. This is a very common starting point for application servers in real projects. Since a Security Group lives inside a network, it is much easier to understand once the surrounding network concepts are clear, so those are explained in detail before the steps.

**What Is Being Created and Why It Exists**

A Security Group is an AWS-managed virtual firewall. Every EC2 instance must be associated with at least one Security Group. When traffic arrives at the AWS network, the Security Group rules are evaluated first, and if the traffic does not match any allowed rule, it is silently dropped, with no reply or error sent to the sender.

Security Groups are stateful, which means they remember the connections they have allowed. If inbound traffic is permitted, the response traffic is automatically allowed back out, even if no outbound rule exists for that response. A good comparison is a reception desk at an office. When a visitor is approved at the entrance, the visitor is also allowed to walk out again without a separate permission slip. This removes the need to define return paths manually for connections such as SSH or HTTP.

In this task the Security Group exists to allow two kinds of access. HTTP access lets users or tools reach a web service running on the instance, and SSH access lets administrators log in securely to manage or troubleshoot the server.

**Fixed Requirements for This Task**

The group name must be nautilus-sg, and the description must be Security group for Nautilus App Servers, so that the group is easy to identify later. It must be created inside the default VPC of the us-east-1 region, because AWS networking is isolated per region and choosing the right region is mandatory. Two inbound rules must exist. One allows TCP traffic on port 80 from anywhere on the internet, and the other allows TCP traffic on port 22 from anywhere on the internet.

**Understanding the Networking Concepts**

Before looking at rules, we need to understand the places where a Security Group sits. These are the VPC, the subnet, the route table with its gateway, and the Network ACL.

A VPC, which stands for Virtual Private Cloud, is your own private, logically isolated network inside AWS. You can think of it as a large private compound that you rent inside a huge shared city. Inside the compound, you decide the address range, the sections, the gates, and the security rules, and other tenants of AWS cannot see into it. A VPC belongs to one region, and it spreads across all the Availability Zones of that region. An Availability Zone is one or more separate data centers inside a region, built so that a failure in one does not affect the others.

Every VPC is given an address range, written in CIDR notation. CIDR, which stands for Classless Inter-Domain Routing, is a compact way of describing a block of IP addresses. In 172.31.0.0/16, the number after the slash says how many of the first bits of the address are fixed, and the remaining bits are free for individual machines. So a /16 block leaves 16 free bits and contains 65,536 addresses. A bigger number after the slash means a smaller block, for example /24 has 256 addresses and /32 is exactly one address. At the extreme, 0.0.0.0/0 fixes no bits at all, so it means every IPv4 address in the world.

AWS creates a default VPC automatically in every region of every account, so that you can launch instances right away. The default VPC in this lab can be seen with the describe command.

```bash
aws configure get region
aws ec2 describe-vpcs
```

The first command confirms that the CLI is working in us-east-1. The second lists the VPCs of that region, and here only one appears. Its important fields are CidrBlock 172.31.0.0/16, which is the address range, IsDefault true, which marks it as the default VPC, State available, and its VpcId, which here is vpc-0e0b7c729952a55c1. The field InstanceTenancy default means instances share physical hardware with other customers, which is normal and cheaper than dedicated hardware. The field BlockPublicAccessStates with InternetGatewayBlockMode off belongs to a newer feature called VPC Block Public Access, and off means that the internet gateway is not being blocked.

A subnet is a smaller slice of the VPC address range, and it lives inside exactly one Availability Zone. If the VPC is the compound, the subnets are the separate buildings inside it. The default VPC has one default subnet in each Availability Zone, and each one is usually a /20 block with 4,096 addresses, of which AWS reserves five for its own use, such as the router and the DNS service. A subnet is called public when its route table sends internet-bound traffic to an internet gateway, and private when it does not. This is a very important point, because the name public or private is not a setting on the subnet itself, it is decided entirely by its routing.

That brings us to the route table and the internet gateway. A route table is a list of rules that decides where network traffic from a subnet should go next, like a signboard at a junction. An internet gateway is the door of the VPC to the internet. The default VPC already has an internet gateway attached, and its route table contains a route sending 0.0.0.0/0 to that gateway, so every default subnet is a public subnet, and instances launched there can receive a public IP address. Private subnets usually reach the internet through a NAT gateway instead, which lets instances start outgoing connections without allowing the internet to start connections to them.

Now come the two layers of filtering. The Security Group works at the level of the instance, or more exactly the instance's network interface, while the Network ACL works at the level of the subnet. A Network ACL, where ACL means Access Control List, is a numbered list of allow and deny rules for the traffic entering and leaving a subnet. To picture it, the Network ACL is the security guard at the gate of the building, who checks everyone entering or leaving the whole building, while the Security Group is the lock on each individual flat door. A packet has to pass both, and each layer has different characteristics.

A Security Group is stateful, supports only allow rules, and evaluates all its rules together, so there is no order, and traffic is allowed if any rule permits it. A Network ACL is stateless, supports both allow and deny rules, and evaluates its rules in order from the lowest rule number to the highest, stopping at the first match, with a final rule marked with an asterisk that denies anything unmatched. Stateless means the Network ACL does not remember connections, so the return traffic must be allowed by its own rule. For example, if inbound SSH on port 22 is allowed, the reply goes back to the client on a random high port, called an ephemeral port, in the range 1024 to 65535, so the outbound rules must allow that range as well. The default Network ACL of a VPC allows all traffic in both directions, which is why it normally stays invisible, while a custom Network ACL starts by denying everything. Each subnet is associated with exactly one Network ACL, but one Network ACL can serve many subnets.

Finally, the words ingress and egress. Ingress means traffic entering a resource, and egress means traffic leaving it. Inbound rules are ingress rules, and outbound rules are egress rules. Every rule has the same parts, namely a protocol such as TCP, UDP, or ICMP, a port or port range, and a source for inbound rules or a destination for outbound rules. The source or destination can be a CIDR block, another Security Group, or a prefix list, which is a named collection of CIDR blocks. In an inbound rule the question is who is allowed to come in, and in an outbound rule the question is where the instance is allowed to go.

Port 80 is the standard port for HTTP, the unencrypted web traffic, and web servers like Apache or Nginx listen on it by default. Port 22 is the standard port for SSH, the encrypted protocol used to administer Linux servers remotely. A port is simply a numbered doorway on a machine, and a service listens behind each one.

**Creating the Security Group Using the AWS Management Console**

The Console gives a visual way to define the rules and helps in understanding how a Security Group is structured. Open the Console with the given login URL and credentials, and then check the region selector at the top right. It must show N. Virginia (us-east-1), because resources created in a different region will not appear here.

Open the EC2 service using the search bar, and in the left menu under Network & Security, choose Security Groups. Click Create security group. In the basic details, enter nautilus-sg as the name and Security group for Nautilus App Servers as the description, and leave the VPC set to the default VPC.

Under inbound rules, add two rules. The first uses the predefined type HTTP, which sets the protocol to TCP and the port to 80, and the source is set to Anywhere IPv4, which means 0.0.0.0/0. The second uses the type SSH, which sets the protocol to TCP and the port to 22, again with the source Anywhere IPv4. After reviewing the rules, create the group. It now exists and can be attached to EC2 instances.

**Creating the Security Group Using the AWS CLI**

The CLI method mirrors how infrastructure is created in automation scripts, and each command maps directly to one AWS API call. The first step creates the Security Group object itself.

```bash
aws ec2 create-security-group \
  --group-name "nautilus-sg" \
  --description "Security group for Nautilus App Servers" \
  --region us-east-1
```

The response contains the GroupId, here sg-0ed86109626b725dc, and the group's ARN, which is its globally unique Amazon Resource Name. The command does not specify a VPC, and when no VPC ID is given, AWS places the group in the default VPC. The group ID is the identifier to rely on, because names are unique only within one VPC, while the ID is unique everywhere.

A new Security Group starts with no inbound rules at all, so nothing can reach the instance, and with one outbound rule that allows everything. The inbound rules are then added one by one. HTTP comes first.

```bash
aws ec2 authorize-security-group-ingress \
  --group-name "nautilus-sg" \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0 \
  --region us-east-1
```

The response shows Return true, and a SecurityGroupRules entry that includes a rule ID of the form sgr-..., the IsEgress value false, which confirms that this is an inbound rule, the protocol tcp, FromPort and ToPort both 80, and CidrIpv4 0.0.0.0/0. The words FromPort and ToPort exist because a rule can cover a range of ports, and a single port simply has the same value in both. Then SSH is added in the same way.

```bash
aws ec2 authorize-security-group-ingress \
  --group-name "nautilus-sg" \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0 \
  --region us-east-1
```

Each rule is stored independently inside the group and gets its own rule ID, which becomes useful when a single rule has to be changed or removed later.

**Verifying the Security Group Configuration**

To confirm that the group and its rules were created correctly, ask AWS for the group details. A table output is easier to read than the JSON for a quick check.

```bash
aws ec2 describe-security-groups --group-name "nautilus-sg" --output table
```

The output is divided into sections. The top part shows the group's description, ID, name, owner account ID, ARN, and the VpcId, which should be the default VPC's ID seen earlier. The IpPermissions sections hold the inbound rules, one for TCP port 80 and one for TCP port 22, each with IpRanges containing 0.0.0.0/0. The IpPermissionsEgress section holds the outbound rules, and here it shows a single rule with IpProtocol -1 and 0.0.0.0/0. The value -1 means all protocols and all ports, so by default, everything leaving the instance is allowed. The name IpPermissions can be confusing, because it simply means inbound permissions, and the table form splits each rule into its own block.

The same information can be requested in JSON, and it matches this description, with two inbound rules for ports 80 and 22 and the open outbound rule.

**Revoking Rules and Finding the Group ID**

This task only adds rules and never removes them, but the opposite operation is worth knowing. Access is withdrawn with the revoke command, and it needs exactly the same description as the rule that was added.

```bash
aws ec2 revoke-security-group-ingress \
  --group-id "sg-0ed86109626b725dc" \
  --protocol tcp --port 22 --cidr 0.0.0.0/0
```

This command uses the group ID, and a convenient way to get it from the name is to pass the JSON output through jq, a tool that filters and reshapes JSON.

```bash
aws ec2 describe-security-groups --group-name "nautilus-sg" --output json \
  | jq '.SecurityGroups[] | {"Name": .GroupName, "ID": .GroupId}'
```

This produces a small object with the name nautilus-sg and its ID. The same can be done without jq, using the built-in query option, which also gives clean text for use in scripts.

```bash
aws ec2 describe-security-groups --group-names nautilus-sg \
  --query "SecurityGroups[0].GroupId" --output text
```

**Internal Behavior and Practical Implications**

Security Groups do not inspect the content of traffic. They evaluate only the protocol, the port, and the source or destination. If a packet matches an allowed rule, it passes, and otherwise it is dropped without any notification. Because of statefulness, allowing inbound SSH automatically allows the server's replies to return to the client, with no extra outbound rule needed.

Opening SSH to the entire internet is acceptable in a lab but risky in production, because automated scanners constantly try passwords and keys on port 22 of every public address. Real deployments restrict SSH to a known IP range or to a bastion host, which is a hardened server that acts as the only entry point to the private network.

**Extra Practical Points Worth Remembering**

The first point concerns the difference between the symptoms of a blocked port and a closed port, which saves a lot of debugging time. When a Security Group drops traffic, the client receives no reply at all, so the connection hangs and finally ends in a timeout. When the traffic reaches the instance but no program is listening on that port, the instance answers with a refusal, and the client immediately sees connection refused. So a timeout points to the Security Group, the Network ACL, or routing, while a refusal points to the service not running or not listening on that port. Also remember that opening port 80 does nothing by itself. A web server must be running and listening, and the firewall inside the operating system, such as firewalld, must allow the port as well.

The second point is a limit of the name-based commands. The option --group-name works with authorize and revoke only for groups in the default VPC. For a group in any other VPC, the command must use --group-id, so using the ID everywhere is a good habit. In the describe command, the official option is --group-names, in the plural, though the shorter singular form also works because the CLI accepts unambiguous abbreviations of option names.

The third point is that the CLI option --cidr handles IPv4 only. The internet in IPv6 is written ::/0, and it needs its own separate rule, so a rule for 0.0.0.0/0 does not open the port for IPv6 clients. If the same rule is added twice, AWS rejects it with the error InvalidPermission.Duplicate, which is harmless.

The fourth point is about safer rules. Instead of opening SSH to everyone, the rule can allow only your own address. The current public address can be found with curl checkip.amazonaws.com, and the rule then uses that address followed by /32, which means exactly that one address. Even better, a rule can name another Security Group as its source instead of a CIDR, for example allowing the database group to accept connections only from members of the application group. This is the cleanest pattern in real architectures, because it keeps working even when instance IP addresses change.

The fifth point is that ping uses ICMP, a different protocol from TCP, so opening ports 80 and 22 does not make the instance answer ping. A separate ICMP rule is needed.

The sixth point is about how rules behave. Changes to a Security Group take effect almost immediately and apply to every instance that uses it. A single instance can have several Security Groups, and the rules of all of them are combined, so one group's allow rule is enough. A rule can never deny anything, because denial exists only through the absence of an allow rule, and the Network ACL is the tool for explicit deny rules, such as blocking one abusive IP address. In some cases a connection that was already established before a rule was removed can keep working until it ends or goes idle.

The seventh point covers limits and deletion. A Security Group belongs to one VPC and cannot be used in another. By default, a group can hold 60 inbound and 60 outbound rules, and a network interface can have up to 5 groups, and these are adjustable quotas. The description cannot be edited after creation, so it should be chosen carefully, while the rules can be changed freely. A Security Group that is still attached to an instance, or referenced by another group's rule, cannot be deleted, and the command fails with a DependencyViolation error until those links are removed. When it is no longer needed, it is deleted with the following command.

```bash
aws ec2 delete-security-group --group-id "sg-0ed86109626b725dc"
```

The eighth point is that every VPC also contains a default Security Group, which allows all traffic between its own members and all outbound traffic, and it gets used silently if an instance is launched without choosing a group. It is wise to create dedicated groups, like nautilus-sg, for each role. Finally, when it is hard to tell which layer is dropping traffic, VPC Flow Logs record the accepted and rejected connections at the network interface, and they show whether traffic was stopped by a Security Group or a Network ACL.

**Key Outcome of This Step**

At the end of this task, a reusable Security Group exists that allows web and administrative access to EC2 instances in the us-east-1 region. It can be attached when launching an instance, or applied to an existing instance. With the key pair from Day 01 and the Security Group from Day 02 ready, the next logical step is launching an EC2 instance that uses both of them.
