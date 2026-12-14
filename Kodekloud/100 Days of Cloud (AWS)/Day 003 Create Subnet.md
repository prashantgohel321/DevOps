**AWS Day 03: Creating a Subnet and Understanding AWS Networking in Depth**

This day is about creating a subnet inside the default VPC. Before the steps, the networking behind it has to be clear, because a subnet is meaningless without knowing what an IP address, a CIDR block, a VPC, and a route table are. So these notes first build the networking foundation from the ground up, then read the real command outputs from the lab, and then perform the task and verify it.

**The Task**

A subnet named datacenter-subnet has to be created inside the default VPC of the `us-east-1` region. It must use a valid CIDR block that fits inside the VPC range and does not overlap with any existing subnet. In the lab, the range 172.31.100.0/24 in the availability zone us-east-1a was used.

<br>
<br>

**Networking Foundations: IP Addresses**

Every device that talks on a network needs an address, so that data knows where to go. An IPv4 address is a 32-bit number, written as four groups of 8 bits, each group shown as a decimal number between 0 and 255. Each group is called an octet, because it holds eight bits. So 172.31.100.10 is really the following binary number.

```
172      .31       .100      .10
10101100 .00011111 .01100100 .00001010
```

An address has two logical parts. The first part is the **network portion**, which says which network the device belongs to, and the second is the **host portion**, which says which device inside that network it is. A postal address is the best comparison. The city and street name identify the neighborhood, which is the network part, and the house number identifies the exact house, which is the host part. All houses on one street share the same street name, and all devices in one network share the same network portion.

The question is *where the network portion ends and the host portion begins*, and that is the job of the subnet mask. A mask is a 32-bit number in which the **ones** mark the **network bits** and the **zeros** mark the **host bits**. The mask 255.255.255.0 is 24 ones followed by 8 zeros, which means the first 24 bits are the network and the last 8 bits are the host. Writing the long mask is clumsy, so the shorter form was invented, which is CIDR notation.

<br>
<br>

**CIDR Notation**

CIDR stands for **Classless Inter-Domain Routing**, and it writes an address together with the number of network bits after a slash. So 172.31.100.0/24 means that the first 24 bits are fixed as the network, and the remaining 8 bits are free for hosts. The number after the slash is called the **prefix length**. The word **classless** refers to the old system of classes A, B, and C, where the network size was fixed by the first number of the address. CIDR removed that rigidity and allows any prefix length from /0 to /32.

The most important formula is the number of addresses in a block. If the prefix is n, then the number of addresses is 2 raised to the power of 32 minus n. For /24, that is 2 to the power 8, which is 256. For /16, it is 2 to the power 16, which is 65,536. For /32, it is 2 to the power 0, which is exactly one address, and for /0 it is the entire IPv4 internet of about 4.29 billion addresses, written as 0.0.0.0/0.

In traditional networking the first address of a block is the network address and the last one is the broadcast address, so the usable hosts are 2 to the power n minus 2. AWS reserves five addresses in every subnet, so the usable count is 2 to the power n minus 5. In a /24 subnet, that gives 251 usable addresses, which matches the **AvailableIpAddressCount** of 251 seen in the lab output. In a /20 subnet, it gives 4,096 minus 5, which is 4,091, and that also matches the count shown for each default subnet. The five reserved addresses of 172.31.100.0/24 are the following. The address .0 is the network address. The address .1 is reserved for the VPC router. The address .2 is reserved for the Amazon DNS server, which always sits at the base of the network plus two. The address .3 is reserved for future use. And the last address, .255, is the broadcast address, which AWS reserves even though it does not support broadcast.

<br>

**Practical Tips to Remember CIDR**

The first tip is the doubling and halving rule. Every time the prefix number goes up by one, the block becomes half as large, and every time it goes down by one, the block doubles. So if /24 is 256 addresses, then /25 is 128, /26 is 64, /27 is 32, and /28 is 16. In the other direction, /23 is 512, /22 is 1,024, /21 is 2,048, /20 is 4,096, /19 is 8,192, /18 is 16,384, /17 is 32,768, and /16 is 65,536. Remember only two anchors, /24 as 256 and /16 as 65,536, and everything else follows by doubling or halving.

The second tip is the block size trick for finding where blocks start. Take the octet where the prefix ends, and subtract its mask value from 256. For /20, the mask is 255.255.240.0, and the interesting octet is the third one, so 256 minus 240 gives 16. That means /20 blocks start every 16 steps in the third octet. This is exactly what the default VPC shows, because its six subnets are 172.31.0.0/20, 172.31.16.0/20, 172.31.32.0/20, 172.31.48.0/20, 172.31.64.0/20, and 172.31.80.0/20. The jumps of 16 are visible. For /22, the mask is 252, so the jump is 4, and for /23 the jump is 2. A /24 always jumps by 1 in the third octet, since it fixes the entire third octet. A /25 splits the fourth octet into two halves starting at 0 and 128, and a /26 splits it into four parts starting at 0, 64, 128, and 192.

The third tip is that the number of host bits tells the story. Thirty-two minus the prefix gives the number of host bits, and the block size is two to that power. If a /20 has 12 host bits, then it is 2 to the power 12, which is 4,096. Thinking in host bits is faster than thinking in network bits.

The fourth tip is to remember the private ranges, which are the three blocks reserved for internal use and never routed on the public internet. These are defined in a standard called RFC 1918. They are 10.0.0.0/8, which has about 16.7 million addresses, 172.16.0.0/12, which covers 172.16.0.0 to 172.31.255.255, and 192.168.0.0/16, which covers 192.168.0.0 to 192.168.255.255. The default VPC address 172.31.0.0/16 therefore sits at the very end of the middle range. These are the addresses you use inside a VPC, and AWS allows VPC ranges only from these private blocks and a few others.

The fifth tip is practical planning. Never overlap ranges between networks that may be connected later. Two VPCs with the same CIDR, or a VPC and the office network with the same CIDR, cannot be peered or connected through a VPN, because the router cannot tell which network a packet belongs to. Companies keep a central sheet of who uses which range, and for a new VPC, choose a unique block, for example 10.20.0.0/16 for production and 10.30.0.0/16 for testing.

The sixth tip is to calculate, never guess. Python is available on almost every Linux server, and its ipaddress module answers all these questions.

```bash
python3 -c "
import ipaddress
n = ipaddress.ip_network('172.31.100.0/24')
print(n.netmask, n.network_address, n.broadcast_address, n.num_addresses)
print(n.subnet_of(ipaddress.ip_network('172.31.0.0/16')))
print(n.overlaps(ipaddress.ip_network('172.31.80.0/20')))
"
```

This prints the mask 255.255.255.0, the network address 172.31.100.0, the broadcast address 172.31.100.255, the count 256, then True because the subnet fits inside the VPC range, and False because it does not overlap the 172.31.80.0/20 subnet. Another useful call is list(ipaddress.ip_network('172.31.96.0/20').subnets(new_prefix=24)), which splits a larger block into sixteen /24 blocks. The tool ipcalc does similar work when it is installed.

<br>
<br>


**Networking Foundations: Other Essential Concepts**

A few more basic ideas are needed for what follows. A **router** is a device that forwards packets between networks, and the address of the router in your own network is called the **default gateway**. A device sends anything that is not in its own network to the gateway. A port is a numbered doorway on a device, and a program listens behind each one, for example 22 for SSH, 80 for HTTP, and 443 for HTTPS. A protocol is the set of rules for the conversation, with TCP giving reliable ordered delivery, UDP giving fast delivery without guarantees, and ICMP being used for diagnostic messages such as ping.

DNS, the Domain Name System, translates names into IP addresses, like a phone book. DHCP, the Dynamic Host Configuration Protocol, automatically gives a device its IP address, mask, gateway, and DNS server when it joins a network. NAT, Network Address Translation, rewrites addresses of packets as they pass a router, so that many devices with private addresses can share one public address to reach the internet. A public IP address is reachable from the internet, and a private IP address works only inside private networks. These ideas will appear again in the AWS components below.

<br>
<br>

**What a VPC Is**

A VPC, the Virtual Private Cloud, is your own **logically isolated network inside AWS**. Imagine renting a large private compound in a huge shared city. You decide its address range, divide it into sections, decide where the gates are, and decide who may enter. Other AWS customers cannot see or reach your compound unless you build a bridge to it. A VPC belongs to one account and one region, and it spreads across all the availability zones of that region.

Creating a VPC requires one decision, which is its primary IPv4 CIDR block. The block must be between /16 and /28, so a VPC can hold from 65,536 down to just 16 addresses. Additional CIDR blocks can be added later as secondary ranges, but planning the first one well avoids trouble. The VPC range is the pool of addresses from which all subnets are carved. A VPC also carries a few settings, namely whether DNS resolution is enabled, whether instances get DNS hostnames, and its tenancy, which is default for shared hardware or dedicated for hardware reserved for you.

Every region of every account contains a default VPC, so that instances can be launched without building a network first. Its components are fixed and predictable. It uses 172.31.0.0/16, it has one default subnet in every availability zone, an internet gateway is attached, a main route table sends internet traffic to that gateway, and a default security group and a default network ACL exist. All default subnets give public IPv4 addresses automatically to new instances, so the default VPC is convenient for learning, but real production systems normally use custom VPCs.

<br>
<br>

**Reading the Default VPC Output**

The command below shows the VPC details in the region.

```bash
aws configure get region
aws ec2 describe-vpcs
```

```bash
aws-client ~ ➜  aws ec2 describe-vpcs 
{
    "Vpcs": [
        {
            "OwnerId": "952871116435",
            "InstanceTenancy": "default",
            "CidrBlockAssociationSet": [
                {
                    "AssociationId": "vpc-cidr-assoc-0f794da990f31ff6b",
                    "CidrBlock": "172.31.0.0/16",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": true,
            "BlockPublicAccessStates": {
                "InternetGatewayBlockMode": "off"
            },
            "VpcId": "vpc-06656eaf7411ece5b",
            "State": "available",
            "CidrBlock": "172.31.0.0/16",
            "DhcpOptionsId": "dopt-0b049ff9fb2ac2e34"
        }
    ]
}
```

The first line confirms the region us-east-1, and the second returns one VPC. In the output, CidrBlock 172.31.0.0/16 is the address range and IsDefault true marks it as the default VPC. The VpcId, which in this lab begins with vpc-06656..., is the unique identifier to use in all later commands. The OwnerId is the 12-digit AWS account number. The InstanceTenancy value default means shared hardware. The DhcpOptionsId points to the DHCP option set, which tells instances which DNS server and domain name to use. The CidrBlockAssociationSet lists the VPC's CIDR blocks and their states, and State available means the VPC is ready. The BlockPublicAccessStates field belongs to a newer protective feature, and the value off for InternetGatewayBlockMode means that nothing is blocking internet gateway traffic.

A quick way to extract only the default VPC's ID in scripts is the following.

```bash
aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query "Vpcs[0].VpcId" --output text
```

<br>
<br>

**Availability Zones**

A region is a geographic area, and it is made of several availability zones. An availability zone, or AZ, is one or more separate data centers with independent power, cooling, and networking, connected to the others in the region by fast low-latency links. The point is fault isolation. If one zone has a power failure or fire, the other zones continue to work, so applications spread across zones survive such failures. The region us-east-1 has six zones, named us-east-1a through us-east-1f, which the lab output confirms with six default subnets.

There is a subtle but very important fact. The zone names such as us-east-1a are mapped randomly for each AWS account, to spread the load, so my us-east-1a may be a different physical zone from yours. The fixed identifier is the AZ ID, such as use1-az4. In the lab output, the subnet in us-east-1a shows the AZ ID use1-az4. The mapping can be listed with this command.

```bash
aws ec2 describe-availability-zones --query "AvailabilityZones[*].[ZoneName,ZoneId]" --output table
```

Whenever zones must be matched across accounts, for example when sharing resources between two accounts, the AZ ID is the right thing to compare, and not the name.

<br>
<br>


**What a Subnet Is**

A subnet is a smaller slice of the VPC range, and it lives entirely inside one availability zone. If the VPC is the compound, a subnet is a separate building inside it, and each building stands on land belonging to one particular zone. Every EC2 instance must be launched into a subnet, and the instance receives its private IP address from that subnet's range. A subnet cannot span two zones, so a design that must survive a zone failure needs at least two subnets in two different zones, with the application running in both.

Seeing the default subnets makes this concrete. The command below lists them.

```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-06656eaf7411ece5b" --query "Subnets[*].CidrBlock"
```

```bash
aws-client ~ ➜  aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-06656eaf7411ece5b" --query "Subnets[*].CidrBlock"
[
    "172.31.48.0/20",
    "172.31.64.0/20",
    "172.31.80.0/20",
    "172.31.32.0/20",
    "172.31.16.0/20",
    "172.31.0.0/20"
]
```

The result is six blocks, 172.31.48.0/20, 172.31.64.0/20, 172.31.80.0/20, 172.31.32.0/20, 172.31.16.0/20, and 172.31.0.0/20. The --filters option narrows down the results on the AWS side, and --query then picks fields on the client side with JMESPath, so the two do different jobs. In the full output, each block belongs to a different zone. The block 172.31.0.0/20 is in us-east-1c, 172.31.16.0/20 in us-east-1a, 172.31.32.0/20 in us-east-1b, 172.31.48.0/20 in us-east-1e, 172.31.64.0/20 in us-east-1f, and 172.31.80.0/20 in us-east-1d. Notice that the order is not alphabetical, which again shows that nothing should be assumed from the letters.

The fields of a subnet in the full output each have a meaning. The AvailabilityZone and AvailabilityZoneId say where it lives. The CidrBlock is its range, and AvailableIpAddressCount is how many addresses are still free, which falls as instances and network interfaces are added. DefaultForAz true marks the default subnet of that zone, and false means it was created manually. MapPublicIpOnLaunch decides whether instances launched in it automatically receive a public IPv4 address, and it is true for the default subnets, but false for the new subnet. AssignIpv6AddressOnCreation, Ipv6Native, and Ipv6CidrBlockAssociationSet are about IPv6, and are empty or false because no IPv6 is configured. EnableDns64 is a feature that lets IPv6-only workloads reach IPv4 services. The PrivateDnsNameOptionsOnLaunch with HostnameType ip-name means instances get a hostname based on their IP, like ip-172-31-100-10.ec2.internal. The MapCustomerOwnedIpOnLaunch field applies only to AWS Outposts, which is AWS hardware inside a customer's own data center. The SubnetArn is the unique Amazon Resource Name, and SubnetId is the identifier that all later commands use.

<br>
<br>

**Public and Private Subnets**

The names public and private are a common source of confusion, because a subnet has no setting called public. A subnet is public only if its route table contains a route sending internet traffic to an internet gateway, and it is private if it does not. To understand this, the next components are needed.

**Route Tables, Internet Gateway, and NAT**

A route table is a list of rules that decides where a packet leaving a subnet should go next. Each rule says that traffic for a destination range should be sent to a target. Every route table automatically contains a local route, which covers the VPC's own range and keeps traffic between subnets inside the VPC. This route cannot be deleted, and it is the reason that all subnets in a VPC can reach each other by default. When several routes match a packet, the most specific one, meaning the one with the longest prefix, wins. This is called longest prefix match. So a route for 10.0.5.0/24 beats a route for 10.0.0.0/16, and both beat 0.0.0.0/0, which is the catch-all default route.

An internet gateway, or IGW, is the door between the VPC and the internet. It is attached to a VPC and is horizontally scaled and highly available, managed entirely by AWS. A subnet becomes public when its route table has the route 0.0.0.0/0 pointing to the IGW. The IGW also performs one-to-one NAT between an instance's private IP and its public IP, so the instance itself never knows its public address, which is why ip addr on the server shows only the private address.

For a private subnet, the instances must not be reachable from the internet, but they still often need to go out, for example to download updates. This is done with a NAT gateway. It is placed in a public subnet and given an Elastic IP, and the private subnet's route table sends 0.0.0.0/0 to it. Instances start connections outward through the NAT gateway, and replies return, but the internet cannot start connections inward. The NAT gateway is a paid service charged per hour and per gigabyte, which makes it a common source of unexpected cost.

Each VPC has a main route table, which is used by every subnet that is not explicitly associated with another table. In the default VPC, the main route table already has the route to the IGW, which is why default subnets are public. A subnet created later inside the default VPC, like datacenter-subnet, has no explicit association, so it silently uses the main route table too, and therefore it is routed like a public subnet. This leads to a practical gotcha, explained below, concerning how to look up its route table.

<br>
<br>

**Public IPs, Private IPs, and Elastic IPs**

Every instance has a private IP address from its subnet range, and this address stays with the instance for its whole life, even through stop and start. A public IPv4 address is optional. If the subnet has MapPublicIpOnLaunch set to true, or if the launch request asks for it explicitly, the instance gets a public address from Amazon's pool. This address is not permanent. It is released when the instance stops and a new one is given on the next start. An Elastic IP is a public address that you allocate to your account and keep until you release it, and it can be moved between instances. It is the right choice for a server that needs a fixed public address. Note that AWS now charges for every public IPv4 address, including auto-assigned ones, at about half a cent per hour, so unused addresses should not be left around.

<br>
<br>

**Other Networking Components Around the Subnet**

An Elastic Network Interface, or ENI, is the virtual network card of an instance. It holds the private IP, the public IP mapping, the MAC address, and the security groups. An instance has a primary ENI, and additional ones can be attached. The IP addresses of a subnet are really handed to ENIs, and this is why a subnet cannot be deleted while any ENI still exists in it.

A security group is the stateful firewall around an instance, which works at the ENI level and has only allow rules, as covered on Day 02. A network ACL is the stateless firewall around a subnet, with numbered allow and deny rules processed in order. The two together form layers of defense. The DHCP option set of a VPC defines the DNS server and the domain name that instances receive, and in the default setup the Amazon-provided DNS at the VPC base plus two answers all queries.

Several components connect networks together. VPC peering links two VPCs directly, and it works only if their CIDR ranges do not overlap. A transit gateway acts as a central hub for many VPCs and on-premises networks. A VPN or Direct Connect joins the VPC with an office or data center. A VPC endpoint lets resources reach AWS services such as S3 privately without going through the internet gateway. Finally, VPC Flow Logs record the accepted and rejected connections at the interface level, and they are the main tool for troubleshooting traffic that vanishes.

<br>
<br>


**A Realistic VPC Design**

A typical production design shows how the pieces fit together. Take a VPC of 10.0.0.0/16. In each of two availability zones, create three /24 subnets, namely a public subnet for load balancers and NAT gateways, a private subnet for application servers, and a deeper private subnet for databases. This gives six subnets, for example 10.0.1.0/24 and 10.0.2.0/24 for public, 10.0.11.0/24 and 10.0.12.0/24 for application, and 10.0.21.0/24 and 10.0.22.0/24 for database, with the last digit pattern showing the zone. The public subnets route 0.0.0.0/0 to the internet gateway. The application subnets route 0.0.0.0/0 to a NAT gateway. The database subnets have no route to the internet at all. Security groups then allow traffic only along the chain, from the load balancer to the application and from the application to the database. Leaving unused ranges free, such as 10.0.100.0/22 onwards, keeps room for future subnets.

<br>
<br>


**Creating the Subnet Using the Console**

The Console shows overlaps visually. After logging in, confirm that the region is N. Virginia (us-east-1), then open the VPC service, choose Subnets in the left menu, and click Create subnet. Select the default VPC, enter datacenter-subnet as the name, and choose the availability zone explicitly, for example us-east-1a. The option No preference works, but a specific zone makes placement predictable. In the IPv4 CIDR block field, enter 172.31.100.0/24. If AWS reports an overlap error, the range is already used, and a nearby unused range such as 172.31.101.0/24 should be selected. After validation passes, create the subnet.

<br>
<br>


**Creating the Subnet Using the CLI**

The CLI method needs the VPC ID and a view of the ranges already in use. The default VPC ID and the existing subnet ranges were shown above. The new subnet is then created with the following command.

```bash
aws ec2 create-subnet \
  --vpc-id vpc-06656eaf7411ece5b \
  --cidr-block 172.31.100.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=datacenter-subnet}]' \
  --region us-east-1
```

```bash
aws-client ~ ➜  aws ec2 create-subnet  --vpc-id vpc-06656eaf7411ece5b --cidr-block 172.31.100.0/24 --availability-zone us-east-1a --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=datacenter-subnet}]' --region us-east-1
{
    "Subnet": {
        "AvailabilityZoneId": "use1-az4",
        "MapCustomerOwnedIpOnLaunch": false,
        "OwnerId": "952871116435",
        "AssignIpv6AddressOnCreation": false,
        "Ipv6CidrBlockAssociationSet": [],
        "Tags": [
            {
                "Key": "Name",
                "Value": "datacenter-subnet"
            }
        ],
        "SubnetArn": "arn:aws:ec2:us-east-1:952871116435:subnet/subnet-00731730894abf882",
        "EnableDns64": false,
        "Ipv6Native": false,
        "PrivateDnsNameOptionsOnLaunch": {
            "HostnameType": "ip-name",
            "EnableResourceNameDnsARecord": false,
            "EnableResourceNameDnsAAAARecord": false
        },
        "SubnetId": "subnet-00731730894abf882",
        "State": "available",
        "VpcId": "vpc-06656eaf7411ece5b",
        "CidrBlock": "172.31.100.0/24",
        "AvailableIpAddressCount": 251,
        "AvailabilityZone": "us-east-1a",
        "DefaultForAz": false,
        "MapPublicIpOnLaunch": false
    }
}
```

The command places the subnet in the given VPC, allocates the chosen range, binds it to the zone, and tags it at the moment of creation. In the response, the subnet gets its own SubnetId, State is available, CidrBlock is 172.31.100.0/24, AvailableIpAddressCount is 251, DefaultForAz is false, and MapPublicIpOnLaunch is false. The tag specification is written in a compact AWS shorthand, where ResourceType names what is being tagged and the tags are a list of Key and Value pairs. Without the tag, the subnet would appear unnamed in the console, because the console's Name column simply displays the tag whose key is Name.

**Verifying the Subnet**

Listing the ranges again shows the new block, 172.31.100.0/24, as the seventh item. The subnet can also be found by its tag.

```bash
aws ec2 describe-subnets --filters "Name=tag:Name,Values=datacenter-subnet" --region us-east-1
```

```bash
aws-client ~ ➜  aws ec2 describe-subnets --filters "Name=tag:Name,Values=datacenter-subnet" --region us-east-1
{
    "Subnets": [
        {
            "AvailabilityZoneId": "use1-az4",
            "MapCustomerOwnedIpOnLaunch": false,
            "OwnerId": "952871116435",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "datacenter-subnet"
                }
            ],
            "SubnetArn": "arn:aws:ec2:us-east-1:952871116435:subnet/subnet-00731730894abf882",
            "EnableDns64": false,
            "Ipv6Native": false,
            "PrivateDnsNameOptionsOnLaunch": {
                "HostnameType": "ip-name",
                "EnableResourceNameDnsARecord": false,
                "EnableResourceNameDnsAAAARecord": false
            },
            "BlockPublicAccessStates": {
                "InternetGatewayBlockMode": "off"
            },
            "SubnetId": "subnet-00731730894abf882",
            "State": "available",
            "VpcId": "vpc-06656eaf7411ece5b",
            "CidrBlock": "172.31.100.0/24",
            "AvailableIpAddressCount": 251,
            "AvailabilityZone": "us-east-1a",
            "DefaultForAz": false,
            "MapPublicIpOnLaunch": false
        }
    ]
}
```

The output should show the subnet ID, the CIDR block, the zone us-east-1a, the zone ID use1-az4, and the VPC association. The filter name tag:Name means the tag with the key Name, and the same pattern works for any tag key.

<br>
<br>

**Why 172.31.100.0/24 Is a Valid Choice**

The default subnets use the third octet ranges 0 to 15, 16 to 31, 32 to 47, 48 to 63, 64 to 79, and 80 to 95, because each /20 covers sixteen values of the third octet. So the VPC range from 172.31.96.0 upwards to 172.31.255.255 is completely free. The block 172.31.100.0/24 sits in the third octet value 100, which is inside the free area, and it stays within 172.31.0.0/16. That is why it does not overlap with anything. Any /24 from 172.31.96.0/24 to 172.31.255.0/24 would also have been valid, and each is exactly 256 addresses.

<br>
<br>

**Internal Behavior After Creation**

Creating the subnet only reserves address space. The subnet then uses the main route table, because it has no explicit association. Since the main route table of the default VPC points 0.0.0.0/0 to the internet gateway, the subnet is public from the routing point of view. However, MapPublicIpOnLaunch is false, so an instance launched here will receive only a private address, and it will not be reachable from the internet unless a public IP or an Elastic IP is assigned at launch or later. Both ingredients, the route and the public address, are needed together. Understanding that these are separate settings is the key to debugging internet access problems.

<br>
<br>


**Extra Practical Points Worth Remembering**

The first point is a gotcha when checking which route table a subnet uses. The command below looks for an explicit association, and it returns an empty list for a subnet that relies on the main route table.

```bash
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=subnet-00731730894abf882"
```

For such a subnet, the main route table must be queried instead, by filtering on the VPC and the main flag.

```bash
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=vpc-06656eaf7411ece5b" "Name=association.main,Values=true" \
  --query "RouteTables[0].Routes"
```

In the default VPC, this shows the local route for 172.31.0.0/16 and a route for 0.0.0.0/0 to an internet gateway whose ID begins with igw-. The attached gateway itself is listed with aws ec2 describe-internet-gateways.

The second point is that the public address setting of a subnet can be changed after creation.

```bash
aws ec2 modify-subnet-attribute --subnet-id subnet-00731730894abf882 --map-public-ip-on-launch
```

The opposite option, --no-map-public-ip-on-launch, turns it off again. This affects only instances launched afterwards, and existing instances keep what they have.

The third point is that a subnet's range cannot be changed after creation. To use a different CIDR, the subnet must be deleted and created again, and deleting works only when it is empty.

```bash
aws ec2 delete-subnet --subnet-id subnet-00731730894abf882
```

If any instance or network interface still exists in it, the command fails with a DependencyViolation error, and the interfaces, including those created by load balancers, NAT gateways, and endpoints, must be removed first. Cleaning up lab resources promptly is a good habit.

The fourth point is that sizing a subnet is a one-way decision, so it should be generous. The smallest subnet AWS allows is /28 with 16 addresses and 11 usable ones, and the largest equals the VPC size. Services such as EKS, Lambda inside a VPC, and load balancers consume many addresses, so subnets for such workloads should not be tiny. A /24 is a comfortable choice for small tiers, and /20 is common for large ones.

The fifth point is about the sample output in the original notes. The example response there shows the availability zone us-east-1f even though the command requested us-east-1a. That can only come from a different run or account, because in the lab run above, the request for us-east-1a returned us-east-1a with the zone ID use1-az4. Always trust the output of the current account, and remember that the zone ID is the stable identifier.

The sixth point is that IPv6 follows the same ideas with bigger numbers. A VPC receives a /56 block from Amazon, and each subnet takes a /64 block, which is a standard size. There is no NAT in IPv6, and instances have public addresses by default, so an egress-only internet gateway is the tool for letting IPv6 instances go out without being reachable from outside.

The seventh point is a set of practical commands for testing networking from inside a server. The command ip addr shows the instance's addresses, and ip route shows its routing table, where the default via line is the VPC router at the subnet base plus one. The command ping tests reachability, and it needs an ICMP rule in the security group. The command traceroute shows the hops, nslookup or dig tests DNS, ss -tlnp shows which programs listen on which ports, and curl against the instance metadata address 169.254.169.254 shows the instance's own details, including its public IP. A useful reading of failures is that a timeout points to a security group, network ACL, or routing problem, while connection refused means that the packet arrived and nothing was listening.

The eighth point is a short memory summary of the whole networking picture. A region contains zones, a VPC spans the region and owns an address range, a subnet is a slice of that range inside one zone, a route table decides where a subnet's traffic goes, an internet gateway is the door to the internet, a NAT gateway lets private subnets go out only, a security group guards the instance, and a network ACL guards the subnet. Every address in a subnet is handed to a network interface, five of them are always reserved, and the CIDR prefix decides the size by the formula two to the power of thirty-two minus the prefix.

<br>
<br>


**Key Outcome of This Step**

At the end of this task, a subnet named datacenter-subnet exists inside the default VPC in us-east-1, carved from the valid and unused range 172.31.100.0/24 and bound to the availability zone us-east-1a, with 251 usable addresses. It can now host EC2 instances. With the key pair from Day 01, the security group from Day 02, and this subnet, all the basic ingredients for launching an EC2 instance are ready, and the next step is to launch one that uses all three.
