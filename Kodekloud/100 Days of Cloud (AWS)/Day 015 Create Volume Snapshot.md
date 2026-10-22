# Cloud (AWS) Day 15: Create Volume Snapshot

This document outlines the solution for the fifteenth task in the AWS migration strategy: creating a backup of an EBS volume by taking a **Snapshot**.

Snapshots are point-in-time backups of your EBS volumes that are stored in Amazon S3. They are crucial for disaster recovery, data migration, and scaling processes.

---

<br>
<br>

- [Cloud (AWS) Day 15: Create Volume Snapshot](#cloud-aws-day-15-create-volume-snapshot)
  - [Task Requirements](#task-requirements)
  - [Method 1: Using the AWS Management Console (UI)](#method-1-using-the-aws-management-console-ui)
    - [Step 1: Login \& Navigate](#step-1-login--navigate)
    - [Step 2: Locate the Target Volume](#step-2-locate-the-target-volume)
    - [Step 3: Create the Snapshot](#step-3-create-the-snapshot)
    - [Step 4: Verification (Wait for Completion)](#step-4-verification-wait-for-completion)
  - [Method 2: Using the AWS CLI](#method-2-using-the-aws-cli)
    - [Step 1: Get the Volume ID](#step-1-get-the-volume-id)
    - [Step 2: Create the Snapshot](#step-2-create-the-snapshot)
    - [Step 3: Wait for Snapshot to Complete](#step-3-wait-for-snapshot-to-complete)
    - [Step 4: Final Verification (Optional)](#step-4-final-verification-optional)
  - [Deep Dive: EBS Snapshots](#deep-dive-ebs-snapshots)
    - [Incremental Backups](#incremental-backups)
    - [Snapshot Storage Location](#snapshot-storage-location)
    - [Restoring from a Snapshot](#restoring-from-a-snapshot)


<br>
<br>

## Task Requirements
* **Resource:** EBS Volume Snapshot
* **Target Volume:** `devops-vol`
* **Snapshot Name:** `devops-vol-ss`
* **Snapshot Description:** `devops Snapshot`
* **Region:** `us-east-1` (N. Virginia)
* **Constraint:** Ensure snapshot status is `completed` before considering the task done.

---

<br>
<br>

## Method 1: Using the AWS Management Console (UI)

This method provides a visual confirmation of the snapshot creation and its progression.

### Step 1: Login & Navigate
1.  Open the **Console URL** provided in your credentials.
2.  Log in with the **Username** (`kk_labs_user_603274`) and **Password** (`sCNXHTns0IG!`).
3.  Ensure you are in the **N. Virginia (us-east-1)** region.
4.  In the search bar, type `EC2` and select **EC2** under Services.

### Step 2: Locate the Target Volume
1.  In the left-hand navigation pane, under the **Elastic Block Store** section, click on **Volumes**.
2.  Locate the volume tagged with the name `devops-vol`.

### Step 3: Create the Snapshot
1.  Select the checkbox next to `devops-vol`.
2.  Click the **Actions** dropdown menu at the top right.
3.  Select **Create snapshot**.
4.  **Description:** Enter `devops Snapshot`.
5.  **Tags:** 
    * Click **Add tag**.
    * **Key:** Enter `Name`.
    * **Value:** Enter `devops-vol-ss`.
6.  Click the orange **Create snapshot** button at the bottom.

### Step 4: Verification (Wait for Completion)
1.  In the left-hand navigation pane, click on **Snapshots**.
2.  Locate your new snapshot `devops-vol-ss`.
3.  Check the **Snapshot state** column. It will initially say `pending`.
4.  Click the refresh icon occasionally until the state changes to `completed`.

---

<br>
<br>

## Method 2: Using the AWS CLI

This method executes the snapshot creation programmatically via the terminal on the `aws-client` host.

### Step 1: Get the Volume ID
First, dynamically fetch the ID of the volume we want to backup.

```bash
VOLUME_ID=$(aws ec2 describe-volumes \
    --filters "Name=tag:Name,Values=devops-vol" \
    --query "Volumes[0].VolumeId" \
    --output text \
    --region us-east-1)

echo "Target Volume ID is: $VOLUME_ID"
```

### Step 2: Create the Snapshot
Use the `create-snapshot` command. We assign the description and the required Name tag in a single execution.

```bash
SNAPSHOT_ID=$(aws ec2 create-snapshot \
    --volume-id $VOLUME_ID \
    --description "devops Snapshot" \
    --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=devops-vol-ss}]' \
    --query "SnapshotId" \
    --output text \
    --region us-east-1)

echo "Snapshot creation initiated. Snapshot ID: $SNAPSHOT_ID"
```

### Step 3: Wait for Snapshot to Complete
Depending on the size of the volume and how much data it contains, this can take a few minutes. We use the AWS CLI `wait` command to pause the script until it finishes.

```bash
echo "Waiting for snapshot to reach 'completed' state..."
aws ec2 wait snapshot-completed \
    --snapshot-ids $SNAPSHOT_ID \
    --region us-east-1
echo "Snapshot successfully completed."
```

### Step 4: Final Verification (Optional)
To verify the snapshot's final properties:

```bash
aws ec2 describe-snapshots \
    --snapshot-ids $SNAPSHOT_ID \
    --query "Snapshots[0].[SnapshotId, State, Description]" \
    --output table \
    --region us-east-1
```
* **Expected Output:** The State should read `completed` and the Description should be `devops Snapshot`.

---

<br>
<br>

## Deep Dive: EBS Snapshots

### Incremental Backups
EBS snapshots are incremental. This means that the first snapshot of a volume saves the entire dataset. However, subsequent snapshots of the exact same volume will only save the blocks of data that have changed since the last snapshot. This drastically reduces backup time and storage costs.

### Snapshot Storage Location
Even though you manage snapshots from the EC2 dashboard, the actual snapshot data is securely stored in **Amazon S3**, which provides 99.999999911% (11 9s) of durability. However, these snapshots are abstracted; you will not see them listed if you go to the S3 bucket dashboard.

### Restoring from a Snapshot
To use a snapshot, you must create a new EBS Volume *from* the snapshot (you cannot "attach" a snapshot directly to an instance). This new volume can then be attached to any EC2 instance in the same Availability Zone.
  