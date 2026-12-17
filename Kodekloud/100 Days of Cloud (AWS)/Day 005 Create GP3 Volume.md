# Cloud (AWS) Day 05: Create GP3 Volume

This task creates a standalone EBS volume of type gp3. A volume of this kind is a virtual hard disk that lives in AWS, and it can later be attached to an EC2 instance. Before the commands, the notes explain the concepts the task depends on, which are EBS, block storage, object storage, the difference between them, and what the name gp3 means.

<br>
<br>

**The Task**

The volume must have the type **gp3** and a size of 2 GiB. It must be created in the `us-east-1` region, in an availability zone of that region, with a Name tag. The documented example uses the name devops-volume, while the lab session used datacenter-volume and the zone us-east-1a. The tag value changes from lab to lab, so the one in the task statement is the one to use.

<br>
<br>

**What Is EBS**

EBS stands for **Elastic Block Store**. It is the <mark><b>AWS service that provides disks for EC2 instances</b></mark>. A volume is a disk, and it behaves exactly like **a physical hard disk or SSD attached to a server**, except that it is virtual and is connected to the instance over the network inside the AWS data center. The word <mark><b>elastic refers to the fact that volumes can be created in seconds, resized while in use, and changed to a different performance level without stopping the server</b></mark>.

Several properties define how EBS behaves. 
- A volume lives inside one availability zone, and it can be attached only to an instance in that same zone. An <mark><b>availability zone is one or more separate data centers in a region</b></mark>, so a volume in `us-east-1a` cannot be attached to an instance in `us-east-1b`. 
- **Data on a volume persists independently of the instance**. If the instance is stopped or even terminated, the volume and its data remain, unless the volume was set to be deleted on termination. By default, the root volume of an instance, the one holding the operating system, is deleted when the instance is terminated, while additional volumes are kept. 
- **EBS volumes are replicated automatically** inside their zone, so the failure of one underlying device does not lose data, but this protection does not cover the loss of the whole zone. 
- A volume is normally attached to one instance at a time. A **feature called Multi-Attach** allows one volume to be attached to several instances, but only for the provisioned IOPS volume types io1 and io2 and only within one zone, and the field `MultiAttachEnabled false` in the lab output confirms that it is not used here. 
- **Volumes can be encrypted** with keys from the AWS Key Management Service, and the lab output shows Encrypted false. 
- A **snapshot** is a point-in-time backup of a volume, stored in S3 behind the scenes, and snapshots are incremental, so after the first full copy only the changed blocks are saved. A snapshot can be copied to other regions and used to create new volumes anywhere, which is also the method to move data between availability zones.

> Think of EBS as an external hard drive that you can plug into a server in a data center. The drive keeps its data when the server is powered off, it can be unplugged from one server and plugged into another one in the same room, and the room in this comparison is the availability zone.

<br>
<br>

**What Is Block Storage**

Block storage is the oldest and most basic way of storing data. The storage device is divided into equal-sized pieces called blocks, and each block has an address. The device knows nothing about files or folders. It only knows how to read or write block number so-and-so. The structure of files and folders is added by the operating system, which puts a file system such as ext4 or XFS on top of the blocks. **When a program changes one line in a file, the operating system rewrites only the few affected blocks, which is why block storage is fast for frequent small changes**.

> A notebook is a good comparison. The pages are the blocks, and you can open page 47, change one sentence, and close it again, without touching any other page. This ability to read and write small pieces at random positions with very low delay, called latency, is the defining strength of block storage.

Block storage is used wherever an operating system or an application needs a real disk. Examples are the root disk of a server holding the operating system, the data directory of a database such as PostgreSQL or MySQL, where the database constantly reads and writes small pages in random places, application servers that keep working files locally, and software that needs a file system with normal permissions and locking. Physical examples are the internal SSD of a laptop or a SAN, a storage area network, in a company data center. On AWS the block storage service is EBS.

<br>
<br>

**What Is Object Storage**

Object storage keeps data as objects in a flat space. There are no blocks and no real folders. Each object has three parts, which are the data itself, a unique name called the key, and metadata, which is a set of descriptive details such as the content type, the size, and custom tags. Objects live in a container called a bucket, and they are read and written through a web API over HTTP, with requests such as put object and get object. An object is handled as a whole. To change one line in a large file, the complete object is uploaded again, and with versioning enabled, as in the Day 04 notes, S3 keeps the older copy as well. The slashes in a key, such as `logs/2026/12/app.log`, only look like folders, and the console displays them that way for convenience.

A good comparison is a warehouse with a receipt system. You hand over a parcel, and you receive a label, which is the key. Later you ask for the parcel by the label, and the warehouse returns the whole parcel. Nobody opens the parcel to change a single item inside it, and the warehouse can grow almost without limit because it never needs to understand what is inside the parcels.

On AWS the object storage service is S3. It is designed for 99.999999999 percent durability, often called eleven nines, because each object is stored across multiple availability zones. It scales to practically unlimited size, it is much cheaper per gigabyte than block storage, and it can be reached from anywhere with the right permissions, from any server, laptop, or application, and not only from one attached instance.

Object storage is used for backups and database dumps, images, videos, and documents for web and mobile applications, static websites, log archives, data lakes for analytics, build artifacts and software packages, and the state files of tools like Terraform when stored in a remote backend. It is the right choice when data is written once or rarely changed, is read as whole files, must be shared widely, must be kept for a long time, or is simply very large.

<br>
<br>

**Block, Object, and File Storage Compared**

The two kinds differ in how data is organized, how it is accessed, what it costs, and what it is good at. Block storage is organized as raw blocks under a file system, accessed by the operating system as a disk, with very low latency and the ability to change a small part of a file, but it is attached to one instance at a time, limited to one availability zone, and billed for the full size whether or not it is full. Object storage is organized as whole objects with keys in a flat bucket, accessed over HTTP by an API, with higher latency, no partial edits, but nearly unlimited size, access from anywhere, high durability across zones, and billing only for what is stored. An operating system cannot boot from an object store or run a database on it directly, and a single EBS volume cannot serve as a shared archive for the whole company.

The practical rule is that block storage is for the data a running server works on, and object storage is for the data the company keeps and shares. A typical design uses both. A PostgreSQL server keeps its live data on an EBS volume, because the database needs fast random access, and nightly backups and archived write-ahead logs are copied to an S3 bucket, because they need cheap, durable, long-term storage.

There is also a third type, file storage, which is worth knowing for completeness. It provides a shared network file system that many servers mount at the same time, like a shared drive in an office. On AWS this is EFS for Linux and FSx for other cases. It sits between the two in behavior, as it offers real files and folders like block storage, but it is shared like object storage.

<br>
<br>

**What gp3 Means**

The name gp3 stands for General Purpose SSD, third generation. The letters gp mean general purpose, the digit 3 is the generation, and SSD says that it uses solid state drives. Before it came gp2, the second generation, and gp3 was introduced as its improvement. The other EBS volume families are io1 and io2 for provisioned IOPS SSD, used for the most demanding databases, st1, throughput optimized HDD, for large sequential workloads such as big data and log processing, and sc1, cold HDD, for rarely accessed data at the lowest price. The first letters carry the meaning, so io is input and output optimized, st is throughput optimized, and sc is cold storage.

To understand the difference between gp2 and gp3, two performance terms are needed. IOPS means **input and output operations per second**, which is how many separate reads and writes the disk can handle each second, and it matters for workloads with many small random operations, such as a busy database. **Throughput is the amount of data moved per second**, measured in MiB/s, and it matters for large sequential transfers, such as reading a big file or running a backup. The unit MiB is the binary megabyte, which is 1,048,576 bytes.

With gp2, performance was tied to the size of the disk. A volume got 3 IOPS for each GiB of size, so a small volume was slow, and to get more speed one had to buy a bigger disk than needed. Small gp2 volumes could also burst up to 3,000 IOPS using credits, which would run out under constant load. With gp3, performance and size are separate. Every gp3 volume, even of 1 GiB, includes a baseline of 3,000 IOPS and 125 MiB/s throughput, with no credits and no bursting. If more is needed, IOPS and throughput can be provisioned independently of the size, for an extra charge, up to limits that AWS has raised over time, so the current maximum values should be checked in the AWS documentation. Provisioning above the baseline is also bounded by a ratio of IOPS to size, so a very small volume cannot be given very high IOPS. The price per GiB is about twenty percent lower than for gp2. For these reasons gp3 is the usual default choice for most workloads, and it is what the lab output shows, with Iops 3000 and Throughput 125 even for a volume of only 2 GiB.

<br>
<br>

**Creating the Volume from the Console**

Log in to the AWS Management Console and confirm that the region is us-east-1 (N. Virginia). Open the EC2 service, and in the left menu under Elastic Block Store, select Volumes and then Create volume. Set the volume type to General Purpose SSD (gp3), the size to 2 GiB, and leave IOPS at 3000 and throughput at 125. Choose an availability zone, for example us-east-1a. This choice is mandatory, because the volume physically lives in that zone, and it must match the zone of the instance that will use it. Under the tags section, add the key Name with the required value, and click Create volume. After a moment, the state shows Available.

<br>
<br>

**Creating the Volume from the CLI**

```bash
aws configure get region
aws ec2 create-volume \
    --volume-type gp3 \
    --size 2 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=datacenter-volume}]' \
    --region us-east-1
```

```bash
aws-client ~ ➜  aws ec2 create-volume --volume-type gp3 --size 2 --availability-zone us-east-1a --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=datacenter-volume}]' --region us-east-1
{
    "AvailabilityZoneId": "use1-az4",
    "Iops": 3000,
    "Tags": [
        {
            "Key": "Name",
            "Value": "datacenter-volume"
        }
    ],
    "VolumeType": "gp3",
    "MultiAttachEnabled": false,
    "Throughput": 125,
    "VolumeId": "vol-09e0232162d02db1c",
    "Size": 2,
    "SnapshotId": "",
    "AvailabilityZone": "us-east-1a",
    "State": "creating",
    "CreateTime": "2026-12-17T01:10:25.000Z",
    "Encrypted": false
}
```

The first command confirms the default region. In the second, `create-volume` is the EC2 API action. The option `--volume-type gp3` chooses the type, and `--size 2` sets the capacity in GiB, where one GiB is 1,073,741,824 bytes. The option `--availability-zone` places the volume, and `--tag-specifications` adds the Name tag at the moment of creation, written as the resource type, here volume, followed by a list of key and value pairs. Without the tag the volume would show a blank name in the console, since the Name column simply displays the tag with the key Name.

The response in the lab was a JSON object. It reported Iops 3000 and Throughput 125, the defaults of gp3. The VolumeType was gp3 and the Size was 2. The AvailabilityZone was us-east-1a, with the AvailabilityZoneId use1-az4, the permanent identifier of the physical zone behind that name. It also showed the new VolumeId, here beginning with vol-09e0, a State of creating, the CreateTime, and Encrypted false. The empty SnapshotId means that the volume was created blank, and not from a snapshot, and MultiAttachEnabled false means that it can be attached to only one instance. The tags list shows the Name tag.

<br>
<br>

**Verifying the Volume**

```bash
aws ec2 describe-volumes
```

```bash
aws-client ~ ➜  aws ec2 describe-volumes
{
    "Volumes": [
        {
            "AvailabilityZoneId": "use1-az4",
            "Iops": 3000,
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "datacenter-volume"
                }
            ],
            "VolumeType": "gp3",
            "MultiAttachEnabled": false,
            "Throughput": 125,
            "Operator": {
                "Managed": false
            },
            "VolumeId": "vol-09e0232162d02db1c",
            "Size": 2,
            "SnapshotId": "",
            "AvailabilityZone": "us-east-1a",
            "State": "available",
            "CreateTime": "2026-12-17T01:10:25.698Z",
            "Attachments": [],
            "Encrypted": false
        }
    ]
}
```

In the lab, this returned a single volume with State available, which confirms that the creating state was a short step. The Attachments list was empty, because no instance uses the volume. The extra field Operator with Managed false says that the volume is owned by the user, and not managed on their behalf by an AWS service. With more volumes in the account, a filter selects the right one.

```bash
aws ec2 describe-volumes \
    --filters Name=tag:Name,Values=datacenter-volume \
    --query "Volumes[].[VolumeId,Size,VolumeType,State,AvailabilityZone]" \
    --output table
```

The filter narrows the results on the AWS side, using the pattern tag:KeyName, and the query then picks only the useful fields on the client side. It is also possible to wait for the volume with aws ec2 wait volume-available --volume-ids vol-09e0232162d02db1c, which returns when the volume is ready, and this is handy in scripts.

<br>
<br>

**Lifecycle of the Volume**

A new volume is created in one availability zone and goes from creating to available. When it is attached to an instance in the same zone, the state becomes in-use, and in the operating system the volume shows up as a new, empty block device. A device is the name Linux gives to a disk. After that, it has to be formatted with a file system and mounted before it can be used. If the volume is detached, it returns to available with its data intact. When deleted, it goes through the deleted state and disappears.

**Using the Volume on an Instance: A Practical Walk-Through**

These steps go beyond the task, but they show what the volume is for. The instance and volume must be in the same zone.

```bash
aws ec2 attach-volume --volume-id vol-09e0232162d02db1c \
    --instance-id i-0123456789abcdef0 --device /dev/sdf
```

The device name /dev/sdf is the name requested at attach time. Then, on the server, find the new disk.

```bash
lsblk
```

On current Nitro-based instances, the disk appears as an NVMe device, for example /dev/nvme1n1, whatever name was requested, because the older names are only hints. NVMe is the modern fast protocol for solid state disks. A new volume has no file system, which can be confirmed.

```bash
sudo file -s /dev/nvme1n1
```

The output data means the disk is blank. Be careful with this check, because running mkfs on a disk that already has a file system destroys its data. Then format, mount, and test it.

```bash
sudo mkfs -t xfs /dev/nvme1n1
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
df -h /data
```

The first command creates an XFS file system, which is the default of Red Hat family systems, and ext4 works equally well. The mount command connects the disk to the folder /data, and df shows its size. To make the mount survive a reboot, add a line to /etc/fstab using the UUID, the permanent unique ID of the file system, because device names can change between boots.

```bash
sudo blkid /dev/nvme1n1
echo 'UUID=<the-uuid> /data xfs defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a
```

The option nofail lets the server boot even if the volume is missing, and running mount -a tests the new line immediately, before a reboot makes a mistake costly. For a PostgreSQL server, the data directory would be placed on such a mount point, so the database keeps its files on a disk that outlives the instance.

<br>
<br>

**Extra Practical Points Worth Remembering**

The first point is cost. An EBS volume is billed for its provisioned size for every hour it exists, even if it is not attached and even if it is empty. For gp3 in us-east-1 the storage price is around eight cents per GiB per month, so a 2 GiB volume costs very little, but forgotten volumes of hundreds of GiB are a classic source of surprise bills. Unattached volumes should be reviewed regularly, and test volumes should be deleted with the command below, which works only on a volume in the available state.

```bash
aws ec2 delete-volume --volume-id vol-09e0232162d02db1c
```

The second point is resizing. A volume can be enlarged while in use with modify-volume, and the type, the IOPS, and the throughput can be changed in the same way, without detaching it.

```bash
aws ec2 modify-volume --volume-id vol-09e0232162d02db1c --size 10
```

The size can only grow and never shrink, and after a modification there is a waiting time of about six hours before the next one. After enlarging, the operating system must also be told, by growing the partition if one exists with growpart and then the file system, with xfs_growfs /data for XFS or resize2fs for ext4. To reduce a volume, a new smaller one must be created and the data copied over.

The third point is backups. Snapshots are the protection against the loss of a volume or a zone, and also the way to copy data to another zone or region.

```bash
aws ec2 create-snapshot --volume-id vol-09e0232162d02db1c --description "datacenter-volume backup"
aws ec2 create-volume --snapshot-id snap-0abc... --availability-zone us-east-1b --volume-type gp3
```

The second command shows how a volume is moved to another zone, by creating it from the snapshot in the new zone. For a consistent copy of a busy file system or database, the application should be quiet or the file system frozen while the snapshot starts. Lifecycle management of snapshots can be automated with Amazon Data Lifecycle Manager, so that backups are taken and old ones removed on a schedule.

The fourth point is encryption. The volume in the lab is unencrypted. Encryption cannot be switched on for an existing volume. The way to encrypt it is to take a snapshot, copy the snapshot with encryption enabled, and create a new volume from the copy. It is much simpler to request encryption at creation time with --encrypted, optionally with --kms-key-id, or to turn on the account setting Encryption by default for the region, so that all new volumes are encrypted automatically, with a negligible performance effect.

The fifth point is the durability of EBS compared with S3. A gp3 volume is designed for an annual failure rate of around 0.1 to 0.2 percent, which is roughly 99.8 to 99.9 percent durability, far below the eleven nines of S3. That is the reason snapshots, which are stored in S3, are needed for any volume with important data, and the reason a database server should never rely on its volume alone.

The sixth point is the Terraform version of this task, which ties the notes to the Terraform labs.

```bash
resource "aws_ebs_volume" "datacenter_volume" {
  availability_zone = "us-east-1a"
  size              = 2
  type              = "gp3"

  tags = {
    Name = "datacenter-volume"
  }
}
```

The argument for the type is named type, and not volume_type as in the CLI. Attaching the volume is done with a separate resource, aws_volume_attachment, which refers to the volume and the instance by their IDs, and creates the dependency order automatically. For gp3, the optional arguments iops and throughput are available when more than the baseline is needed, and encrypted = true turns on encryption.

The seventh point is a note on the documented example. In the documentation example, the output shows the zone name without the zone ID and uses a different volume name and ID than the lab session. All IDs, such as vol-..., are unique per creation, so the ID from the notes must never be reused in a later command. The command output must always be read for the real ID, or the ID extracted for scripts.

```bash
VOL_ID=$(aws ec2 create-volume --volume-type gp3 --size 2 --availability-zone us-east-1a \
  --query VolumeId --output text)
```

The eighth point is that EBS is not the only disk an instance can have. Some instance types come with an instance store, a disk physically inside the host server. It is very fast, but its data is lost when the instance is stopped or the hardware fails, so it is suitable only for temporary data, such as caches and scratch space. EBS is the choice for anything that must survive.

<br>
<br>

**Key Outcome**

At the end of this task, a standalone gp3 EBS volume of 2 GiB exists in us-east-1a, tagged with its Name, in the available state with no attachments. It has the gp3 baseline of 3,000 IOPS and 125 MiB/s, it is unencrypted, and it is ready to be attached to an EC2 instance in the same zone, formatted, and mounted. The theory behind it is that EBS provides block storage, which is the disk-like, low-latency kind that servers and databases need, while S3 provides object storage, which is the cheap, durable, shared kind that holds backups, media, and archives, and gp3 is the modern general purpose SSD type where speed is set separately from size.
