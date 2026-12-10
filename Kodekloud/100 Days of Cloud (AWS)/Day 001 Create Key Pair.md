**AWS Day 01: Creating a Key Pair for Secure EC2 Access**

This is the first practical step in the AWS learning journey, and it is about creating a key pair. A key pair may look like a small formality, but it is the foundation of how secure access to Linux-based EC2 instances works. EC2, the Elastic Compute Cloud, is the AWS service that gives you virtual servers, which AWS calls instances. Every instance you create later will depend on this key pair for login, troubleshooting, automation, and recovery. If this step is not understood properly, many later problems will look confusing and be hard to debug.

The goal of this task is to create one reusable key pair named devops-kp in the us-east-1 region, using both the AWS Console and the AWS CLI, and to understand what really happens internally when a key pair is created and used.

**What We Are Creating and Why It Exists**

A key pair is a cryptographic identity used for SSH access. SSH, which stands for Secure Shell, is the protocol used to open a secure terminal session on a remote Linux server. Instead of logging in with a username and password, SSH uses cryptographic proof, which is based on two mathematically linked keys. One is the private key, and it must stay only with you. This is the file that gets downloaded to your machine. The other is the public key, and it is stored by AWS. When an EC2 instance is launched, AWS places the public key inside the instance. When you log in, your SSH client proves that it owns the private key matching the public key already present on the server, and if the proof matches, access is granted.

A good way to picture this is a padlock and its key. The public key is the padlock, which can be copied and fixed on many doors, and nobody can open it without the matching key. The private key is the only key that opens that lock, and you keep it with you. Putting the padlock on a server is harmless, but losing the key means you cannot open the door.

AWS never stores your private key, and this design is intentional. It means AWS cannot log into your servers, but it also means that if you lose the private key, access to the instance is lost for good, unless some other recovery method exists.

**Fixed Requirements for This Task**

The key pair must follow these exact parameters, so that later examples and commands keep working consistently. The resource is a Key Pair. The name must be devops-kp. The algorithm must be RSA, the most widely supported public-key algorithm for SSH. The region must be us-east-1, which is the North Virginia region.

AWS resources are region-scoped, meaning a key pair created in one region cannot be used in another region. This becomes very important later when you work with several environments, because the same key name has to be created again in each region where you launch instances.

**Understanding the Terms**

A key pair is a logical object in AWS that represents a public key stored by AWS and a private key stored by you. The private key never leaves your machine unless you copy it yourself.

RSA is the algorithm used to generate the keys. In simple terms, it is the mathematical method that links the public and private keys in a way that cannot be guessed or reversed. The name comes from its three inventors, Rivest, Shamir, and Adleman.

A PEM file is a plain text file that contains the private key in a format understood by OpenSSH, which is the default SSH client on Linux, macOS, and modern Windows PowerShell. A PPK file is the same private key converted to the format used by PuTTY, an older SSH client common on Windows.

A region is a physically separate group of data centers, and resources created in one region are isolated from other regions unless you copy or recreate them.

The key fingerprint is a short hash that identifies a key, and we will see it in the output of the CLI. It works like a passport number. It does not reveal the key, but it lets you recognize and compare it.

**Creating the Key Pair Using the AWS Console**

The AWS Management Console is the web-based interface. This method is useful when you are new, when you want visual confirmation, or when you are explaining concepts to others.

Open the AWS Console URL that came with your credentials and log in with the given username and password. After logging in, first check the region selector at the top right of the screen. It must show N. Virginia (us-east-1), and if it shows another region, change it before doing anything else. Then type EC2 in the global search bar at the top, and open the EC2 service from the results.

In the left navigation menu, scroll to the section named Network & Security and click Key Pairs. This page lists all key pairs that already exist in the selected region. Click the Create key pair button, and a form appears. Enter devops-kp as the name, select RSA as the key pair type, and for the private key file format choose PEM if you use Linux, macOS, or PowerShell. Choose PPK only if you plan to use PuTTY.

When you click Create key pair, AWS generates the key material. The public key is stored by AWS, and the private key is sent once to your browser and downloaded immediately. This is the only time AWS will ever show you this private key. Save the file safely, because if it is deleted or lost, it cannot be recovered or downloaded again.

**Creating the Key Pair Using the AWS CLI**

The CLI method is closer to how automation and real production work is done. Everything happens from the terminal, and nothing depends on clicking buttons. Before creating the key pair, the CLI must know who you are and which region to work in. That is done with aws configure, which stores your access credentials and default region locally.

```bash
aws configure
```

During this process you provide the Access Key ID and the Secret Access Key, which are long-lived credentials tied to an IAM user. IAM is the AWS service that manages users and permissions. You also give us-east-1 as the default region and json as the default output format.

After that, the key pair can be created with one command.

```bash
aws ec2 create-key-pair \
  --key-name devops-kp \
  --key-type rsa \
  --query 'KeyMaterial' \
  --output text > devops-kp.pem
```

Internally, this command calls the EC2 API, which is the interface through which programs talk to the EC2 service. AWS generates the public and private keys together, stores the public key, and returns the private key once in the response. The option --query 'KeyMaterial' picks only the private key text out of the full response, using a query language called JMESPath. The option --output text prints it as clean text and not as JSON, and the redirection symbol > writes that text straight into a file named devops-kp.pem. If any of these options is removed or changed incorrectly, the resulting file may be unusable for SSH.

**What Happens Without the Query Option**

My own experiment showed this clearly. If we do not specify --query, the whole response is saved, not just the private key. I ran the following command and saved the output with tee, which prints the output on the screen and also writes it into a file.

```bash
aws ec2 create-key-pair --key-name test2 --key-type rsa --output json | tee temp.pem
```

The response was a JSON object with the fields KeyPairId, KeyName, KeyFingerprint, and KeyMaterial. The private key sits inside KeyMaterial as one long string, in which line breaks appear as the characters \n. So the file temp.pem is not a PEM file at all, it is a JSON document with a key hidden inside. SSH cannot use such a file and would reject it with an error like invalid format. This is why the earlier command uses both the query and the text output, so that only the key text is written, with real line breaks, starting with the line BEGIN RSA PRIVATE KEY. One more small point is that tee also prints the secret key on the screen, so anyone watching the screen, or any terminal log, could see it. Avoid that with real keys.

**Securing the Private Key on the Local System**

SSH clients are strict about private key permissions. If other users on the system can read the file, SSH refuses to use it and prints a warning that the permissions are too open.

```bash
chmod 400 devops-kp.pem
```

This mode means that the owner can read the file, nobody can write to it, and no other user has any access. This step is mandatory on Linux and macOS.

**Verifying the Key Pair Exists in AWS**

To confirm that the key pair was created and stored in AWS, use this command.

```bash
aws ec2 describe-key-pairs --key-names devops-kp
```

It queries AWS for the metadata of the key pair. The output includes the key name, key type, creation time, key pair ID, and fingerprint. Here the fingerprint is a hash that uniquely represents the key, and it is used for verification and auditing.

**Listing and Deleting Key Pairs**

Running the same command without a name lists all key pairs in the current region. In my lab the default output was in table form, and it showed one block per key pair, with the fields CreateTime, KeyFingerprint, KeyName, KeyPairId, and KeyType. For example, there were keys named datacenter-kp, datacenter-kp2, and datacenter-kp3. Each fingerprint was a long set of colon-separated hexadecimal pairs, and each key pair had its own ID starting with key-.

```bash
aws ec2 describe-key-pairs
```

When there are many key pairs, the full output is too long. A neat way to see only the names is to use a query and a table output.

```bash
aws ec2 describe-key-pairs --query "KeyPairs[*].KeyName" --output table
```

Here KeyPairs[*].KeyName means, for every item in the KeyPairs list, take only the KeyName. The result was a simple one-column table with the names test2, datacenter-kp, datacenter-kp3, test, and datacenter-kp2. Notice that the order is not alphabetical, because AWS does not guarantee any order.

To delete a key pair, use the following command.

```bash
aws ec2 delete-key-pair --key-name "test2"
```

The response showed the KeyPairId of the deleted key and Return as True. Deleting a key pair from AWS does not delete the private key file on your machine, so that file should be removed separately if it is no longer needed.

**Checking the Region in Use**

To see which region the CLI is currently using, run the following.

```bash
aws configure get region
```

This is worth checking whenever a resource seems to be missing, because most of the time it is simply being searched for in the wrong region.

**Extra Practical Points Worth Remembering**

First, a correction to a statement commonly repeated about deleting key pairs. Deleting a key pair in AWS does not lock you out of a running instance. When an instance is launched, the public key is copied into the file ~/.ssh/authorized_keys of the default user, usually by a startup tool called cloud-init. After that, the instance holds its own copy, and AWS deleting its record changes nothing on the running machine. As long as you still have the private key file, you can keep logging in. What deletion actually stops is launching new instances with that key name. Also, a key pair is attached only at launch. You cannot change the key pair of an existing instance from the console, and fixing a lost key usually means adding a new public key to authorized_keys by another route, such as AWS Systems Manager or attaching the disk to a helper instance.

Second, when you redirect the key into a file, there is a short moment when the file exists with default permissions, before chmod 400 is applied. To avoid that, create the file with restricted permissions from the start by running the command in a subshell with a strict umask, like this.

```bash
(umask 077; aws ec2 create-key-pair --key-name devops-kp --key-type rsa \
  --query 'KeyMaterial' --output text > devops-kp.pem)
```

A umask is a setting that removes permissions from newly created files, and 077 removes all access for everyone except the owner. Even then, run chmod 400 afterwards to make it read-only.

Third, a trap on Windows. In Windows PowerShell 5.1, the > redirection saves files in UTF-16 encoding, which silently breaks the key file, so SSH says the key is invalid even though it looks fine. Use the option --output text with Out-File -Encoding ascii, or use PowerShell 7, or create the key with the Console instead.

Fourth, you can verify that a private key file really matches the key stored in AWS. For keys created by AWS, the fingerprint shown is a SHA-1 hash of the private key in DER format, which is a binary encoding of the key. You can compute the same fingerprint locally and compare it.

```bash
openssl pkcs8 -in devops-kp.pem -nocrypt -topk8 -outform DER | openssl sha1 -c
```

If the result equals the KeyFingerprint from describe-key-pairs, the file is the right one. This is very useful when you have many old .pem files and do not remember which belongs to which key pair. For keys that you imported yourself, AWS uses an MD5 hash of the public key instead, so the two kinds of fingerprints should not be compared with each other.

Fifth, you can recover the public key from a private key file at any time.

```bash
ssh-keygen -y -f devops-kp.pem
```

This prints the public key in the format used by authorized_keys. Also, the describe command has an option --include-public-key, available in recent CLI versions, which shows the public key stored in AWS.

Sixth, you do not always have to let AWS generate the keys. The command aws ec2 import-key-pair lets you upload a public key you created yourself with ssh-keygen. This is more secure, because the private key is then never created on AWS or sent over the network, and it is commonly used by security-conscious teams. Also, besides RSA, AWS supports the ed25519 key type, which gives shorter keys and is the modern recommendation, but it works only for Linux instances and cannot be used with Windows instances. The CLI also has a --key-format option to choose pem or ppk directly.

Seventh, once an instance is running, the login command looks like this.

```bash
ssh -i devops-kp.pem ec2-user@<public-ip>
```

The default username depends on the image, not on you. It is ec2-user for Amazon Linux, ubuntu for Ubuntu, and admin for Debian, among others. Using the wrong username gives a Permission denied error that looks exactly like a key problem, so check the username first when login fails. The option -v shows a detailed trace that helps in debugging.

Eighth, creating a key pair with a name that already exists fails with the error InvalidKeyPair.Duplicate, so choose a new name, or delete the old one first. And the CLI user needs permissions to do these operations, namely ec2:CreateKeyPair, ec2:DescribeKeyPairs, and ec2:DeleteKeyPair. If any is missing, the call fails with an UnauthorizedOperation error.

Ninth, never paste a real private key into notes, chats, or Git repositories. The experiment above printed a full private key on the screen. That one was a test key that was deleted immediately afterwards, which is the correct habit, but a real key should be treated like a password. Keep .pem files out of repositories by adding *.pem to .gitignore.

**Summary of What I Learned**

A key pair is not just a file, it is a trust relationship between my machine and AWS-managed servers. AWS stores only the public key and never the private key. Regions isolate resources, so being consistent about the region matters. Console actions and CLI commands both call the same AWS APIs, but the CLI shows how real automation works. Without the query option, the CLI saves the entire response, and that file cannot be used for SSH. And protecting the private key locally is just as important as creating it.

With this foundation in place, the next logical step is to launch an EC2 instance that uses this key pair for secure access.
