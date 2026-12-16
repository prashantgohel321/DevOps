# Terraform Level 1: Creating an EC2 Key Pair with Terraform

This task creates an EC2 key pair using Terraform instead of the console or the AWS CLI. It covers the Terraform fundamentals a beginner needs, namely providers, the lock file, resources, references, state, and the init, validate, plan, and apply workflow. It also reads the debug logs line by line to show what Terraform does internally at each step.

<br>
<br>


**The Task**

The Terraform code must live in a single file named main.tf inside /home/bob/terraform. The key pair must have the name devops-kp in AWS and the type RSA, and the private key must be saved locally at /home/bob/devops-kp.pem. A variant of this task uses the name nautilus-kp and the path /home/bob/nautilus-kp.pem, and the code is identical apart from those two values. The directory already contains a provider.tf file, so main.tf starts empty.

<br>
<br>


**Terraform Basics for a Beginner**

**Infrastructure as Code** means describing the infrastructure you want in text files and letting a tool create it, instead of clicking through a web console. The files can be stored in Git, reviewed, repeated for another environment, and destroyed again with one command. Terraform is one such tool, and it is cloud-neutral, so the same workflow works for AWS, Azure, Google Cloud, and many other platforms.

Terraform is declarative. The files describe the end state, for example one key pair named `devops-kp` must exist, and Terraform works out the steps to get there. If the key pair already exists in the right form, Terraform does nothing, and if it differs, Terraform changes only the difference. A script in Bash would instead say what commands to run, and would need extra logic to avoid creating things twice.

The language of the files is HCL, the `HashiCorp Configuration Language`, and the files end in .tf. Terraform reads every .tf file in the current directory and merges them into one configuration, so splitting code into main.tf, provider.tf, and others is only a matter of organization. One directory is one Terraform project, which Terraform calls a root module.

The standard workflow has these stages. Write the code, run terraform init to prepare the directory, run terraform validate to check the code, run terraform plan to preview the changes, run terraform apply to make them, and later run terraform destroy to remove everything. Terraform keeps a record of what it created in a state file, which is explained below.

<br>
<br>

**The Given provider.tf**

The lab supplies this file, and it must be understood, because it explains why `main.tf` needs no provider block.

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "5.91.0"
    }
  }
}

provider "aws" {
  region                      = "us-east-1"
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  s3_use_path_style = true

  endpoints {
    ec2 = "http://aws:4566"
    s3  = "http://aws:4566"
    iam = "http://aws:4566"
    # ... many more services, all pointing to http://aws:4566
  }
}
```

A **provider** is a plugin that teaches Terraform how to talk to one platform, and it is **a separate program downloaded from a registry**. The required_providers block inside the terraform block says which providers the project needs. The source value `hashicorp/aws` means the publisher hashicorp and the provider aws, which is fetched from `registry.terraform.io`, and the version value `5.91.0` pins one exact release. Version constraints can also use operators, such as >= 5.0, which means that version or newer, and ~> 5.0, which allows any 5.x release but never 6.0.

The provider block configures the provider itself. The region sets the default AWS region. The flags `skip_credentials_validation` and `skip_requesting_account_id` stop the provider from calling the sts service at startup to verify the credentials and look up the account number, and the `s3_use_path_style` flag makes S3 addresses look like `host/bucket` instead of `bucket.host`. The endpoints block is the most interesting part. By default the provider talks to the real AWS service addresses, but here every service is redirected to `http://aws:4566`. That address is `LocalStack`, a tool that imitates the AWS APIs on a single machine, so everything in this lab runs against a simulated AWS and nothing touches a real account. The debug logs confirm it, because the HTTP requests go to `http://aws:4566`, the responses carry the header `x_localstack=true`, and the authorization header shows the dummy access key foo. The code written for `LocalStack` works unchanged on real AWS once the endpoints block is removed.

Since `provider.tf` and `main.tf` are merged, the provider block exists already, and `main.tf` must not repeat it. Defining the same provider configuration twice fails during init with the error Duplicate provider configuration, and the message names the file where the first definition was found. One tempting fix is to delete provider.tf. That is risky in this lab, because it also deletes the endpoints and skip flags, and the next run would then try to reach the real AWS. The correct fix is to keep `provider.tf` and write only resources in `main.tf`.

<br>
<br>


**Checking Required Providers**

The command below lists which providers the configuration needs.

```bash
terraform providers
```

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform providers

Providers required by configuration:
.
└── provider[registry.terraform.io/hashicorp/aws] 5.91.0

```

The output is a tree that shows provider[registry.terraform.io/hashicorp/aws] 5.91.0 as required by the configuration. At this stage it reads only the files, so it works before init.

A related command prints the full schema of every provider, which is a description of all resource types and their arguments.

```bash
terraform providers schema -json
```

Run before init, it fails.

```text
Error: Inconsistent dependency lock file
  - provider registry.terraform.io/hashicorp/aws: required by this configuration but no version is selected
To make the initial dependency selections ... run: terraform init
```

The reason is that the configuration needs the AWS provider, but no version of it has been selected and recorded in the dependency lock file, and the provider program has not been downloaded. The schema comes from the provider program itself, so it can only be shown after initialization.

<br>
<br>

**terraform init in Detail**

```bash
terraform init
```

Init prepares the working directory. To see exactly what it does, run it with debug logging, which prints every internal step.

```bash
TF_LOG=debug terraform init
```

<br>

<details>
<summary>Output</summary>

```bash

bob@iac-server ~/terraform via 💠 default ✖ TF_LOG=debug terraform init
2026-12-15T01:53:10.788Z [INFO]  Terraform version: 1.11.0
2026-12-15T01:53:10.788Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-15T01:53:10.788Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-15T01:53:10.788Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-15T01:53:10.788Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-15T01:53:10.788Z [INFO]  Go runtime version: go1.23.3
2026-12-15T01:53:10.788Z [INFO]  CLI args: []string{"terraform", "init"}
2026-12-15T01:53:10.788Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-15T01:53:10.788Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-15T01:53:10.788Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-15T01:53:10.788Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-15T01:53:10.788Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-15T01:53:10.788Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-15T01:53:10.788Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-15T01:53:10.788Z [INFO]  CLI command args: []string{"init"}
Initializing the backend...
2026-12-15T01:53:10.789Z [DEBUG] checking for provisioner in "."
2026-12-15T01:53:10.792Z [DEBUG] checking for provisioner in "/usr/bin"
Initializing provider plugins...
- Finding hashicorp/aws versions matching "5.91.0"...
2026-12-15T01:53:10.792Z [DEBUG] Service discovery for registry.terraform.io at https://registry.terraform.io/.well-known/terraform.json
2026-12-15T01:53:10.866Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/aws/versions
2026-12-15T01:53:10.921Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/aws/5.91.0/download/linux/amd64
2026-12-15T01:53:10.933Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-aws/5.91.0/terraform-provider-aws_5.91.0_SHA256SUMS
2026-12-15T01:53:11.018Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-aws/5.91.0/terraform-provider-aws_5.91.0_SHA256SUMS.72D7468F.sig
- Installing hashicorp/aws v5.91.0...
2026-12-15T01:53:12.685Z [DEBUG] Provider signed by 34365D9472D7468F HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
2026-12-15T01:53:12.687Z [WARN]  expired openpgp key from HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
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

```

</details>
<br>


The variable `TF_LOG` sets the log level, and the levels from most to least detailed are `TRACE`, `DEBUG`, `INFO`, `WARN`, and `ERROR`. The text before the command sets the variable for that one command only. The log goes to standard error, so it can be saved with 2> `init.log`, or with the variable `TF_LOG_PATH` set to a file name. The variables `TF_LOG_CORE` and `TF_LOG_PROVIDER` set the level separately for Terraform itself and for the provider plugins.

The first lines of the log show the Terraform version `1.11.0` and the libraries inside it, such as the HCL parser and the go-cty type system. Then comes a very useful part, which shows where Terraform looks for its configuration and plugins. It tries to open the **CLI configuration file** `/home/bob/.terraformrc` and notes that the file does not exist and that this is fine. That file is where settings such as a network mirror or a plugin cache are placed. Then it lists directories searched for already available providers, namely `terraform.d/plugins` in the current folder, `~/.terraform.d/plugins`, `~/.local/share/terraform/plugins`, `/usr/local/share/terraform/plugins`, and `/usr/share/terraform/plugins`, and ignores them because they do not exist. If a provider were found in one of those folders, Terraform would use it and skip the download, which is the idea behind the local mirrors described in the earlier notes on provider mirrors. Because neither a CLI configuration nor a local copy exists, the provider comes from the public registry.

The download sequence shows in the log as web requests. Terraform first asks `https://registry.terraform.io/.well-known/terraform.json`, which is service discovery and tells it where the registry APIs live. Then it requests the list of versions at `/v1/providers/hashicorp/aws/versions` to find the one matching the pinned `5.91.0`. Then it requests `/v1/providers/hashicorp/aws/5.91.0/download/linux/amd64`, which returns the download address for the right operating system and processor. It then fetches from `releases.hashicorp.com` the `SHA256SUMS` file, which lists the expected checksum of the package, and a signature file ending in `.sig`. Terraform verifies the signature, and the log says that the provider was signed by key `34365D9472D7468F`, HashiCorp Security. A warning line about an expired OpenPGP key also appears. It means that the expiry date of the signing key has passed, and Terraform continues anyway, while the checksum comparison still guarantees that the downloaded file matches the published one. Finally, the provider is installed, and the message says Installed hashicorp/aws v5.91.0 (signed by HashiCorp).

Init creates two things in the project folder. The first is the hidden `.terraform` directory, where the downloaded providers are stored. A tree view shows the layout.

```bash
tree -fpa
```

<br>

<details>

<summary>Output</summary>

```bash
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
```

</details>

<br>

The options mean f for full paths, p for permissions, and a for hidden files. The provider path reads `.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/`, which encodes the registry host, the publisher, the provider name, the version, and the platform. Inside are `LICENSE.txt` and the executable `terraform-provider-aws_v5.91.0_x5`, where the ending x5 refers to version 5 of the protocol that Terraform and plugins use to communicate. This binary does the real work of calling the AWS API.

The second is the file `.terraform.lock.hcl`, the dependency lock file.

```bash
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.91.0"
  constraints = "5.91.0"
  hashes = [
    "h1:rqkcSC4Ou2D7QZTrm/VU+71Ulqqwp8mU9jx3FVYnMCo=",
    "zh:03ee14261b25aee9...",
    ...
  ]
}
```

It records the exact version chosen, the constraint that was in the configuration, and a list of checksums. The entries starting with `zh:` are hashes of the zip package as published by the registry, and the entry starting with `h1:` is a hash of the unpacked provider files. On later runs Terraform checks any provider it uses against these hashes, so nobody can quietly swap a different file. The lock file must be committed to Git so that the whole team and every pipeline get the same provider versions, and the `.terraform` directory must not be committed, because it can be recreated at any time. The header of the file says that it is maintained automatically and should not be edited by hand.

<br>
<br>

**Finding Resource Types and Their Arguments**

The question of which resource types exist and which arguments each takes can be answered from the schema, once init has finished. The first command below lists all resource types of the AWS provider and filters them with grep.

```bash
terraform providers schema -json | jq -r '.provider_schemas[].resource_schemas | keys[]' | grep -i s3
```

<br>
<details>

<summary>Output</summary>

<img width="397" height="222" alt="image" src="https://github.com/user-attachments/assets/63282447-68e4-4a5f-ab73-1acbf81bcab5" />

<img width="593" height="380" alt="image" src="https://github.com/user-attachments/assets/8a2d1a93-0c4b-4859-8dd1-6bd474f33f08" />

<img width="466" height="217" alt="image" src="https://github.com/user-attachments/assets/8375d5ba-375f-4379-b3a4-a574f01128f7" />

<img width="623" height="522" alt="image" src="https://github.com/user-attachments/assets/6bb44f7f-8f48-4906-9cc6-3b8d4ecdf826" />

<img width="562" height="485" alt="image" src="https://github.com/user-attachments/assets/8a2d87e5-fd9e-494a-8d28-5c1f96fe9eeb" />


```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq -r '.provider_schemas[].resource_schemas | keys[]' | grep -i s3
aws_datasync_location_s3
aws_dms_s3_endpoint
aws_s3_access_point
aws_s3_account_public_access_block
aws_s3_bucket
aws_s3_bucket_accelerate_configuration
aws_s3_bucket_acl
aws_s3_bucket_analytics_configuration
aws_s3_bucket_cors_configuration
aws_s3_bucket_intelligent_tiering_configuration
aws_s3_bucket_inventory
aws_s3_bucket_lifecycle_configuration
aws_s3_bucket_logging
aws_s3_bucket_metric
aws_s3_bucket_notification



bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq -r '.provider_schemas[].resource_schemas | keys[]' | grep -i key
aws_api_gateway_api_key
aws_api_gateway_usage_plan_key
aws_appsync_api_key
aws_cloudfront_key_group
aws_cloudfront_key_value_store
aws_cloudfront_public_key
aws_cloudfrontkeyvaluestore_key
aws_dx_macsec_key_association
aws_ebs_default_kms_key
aws_grafana_workspace_api_key
aws_iam_access_key
aws_iam_user_ssh_key
aws_ivs_playback_key_pair
aws_key_pair
aws_keyspaces_keyspace
aws_keyspaces_table
aws_kms_custom_key_store
aws_kms_external_key
aws_kms_key
aws_kms_key_policy
aws_kms_replica_external_key
aws_kms_replica_key
aws_lightsail_bucket_access_key
aws_lightsail_key_pair
aws_paymentcryptography_key
aws_paymentcryptography_key_alias
aws_route53_key_signing_key
aws_transfer_ssh_key
```

</details>

<br>

The JSON has a `provider_schemas` object with one entry per provider, and each has `resource_schemas`, `data_source_schemas`, and the provider's own schema. The jq expression goes into each provider, takes the list of resource names with keys, and the `[]` prints them one per line, while `-r` removes quotation marks. Searching for s3 shows names such as `aws_s3_bucket` and `aws_s3_bucket_acl`, and searching for key shows `aws_key_pair`, `aws_kms_key`, and `aws_iam_access_key`. The same list is in the provider documentation on the registry website, but the schema command works offline and always matches the exact installed version.

To see every argument of one resource, ask for its attributes.

```bash
terraform providers schema -json | jq '.provider_schemas["registry.terraform.io/hashicorp/tls"].resource_schemas["tls_private_key"].block.attributes'
```

<br>

<details>

<sumary>Output</summary>

```bash
bob@iac-server ~/terraform via 💠 default ➜  terraform providers schema -json | jq '.provider_schemas["registry.terraform.io/hashicorp/tls"].resource_schemas["tls_private_key"].block.attributes'
{
  "algorithm": {
    "type": "string",
    "description": "Name of the algorithm to use when generating the private key. Currently-supported values are: `RSA`, `ECDSA`, `ED25519`. ",
    "description_kind": "plain",
    "required": true
  },
  "ecdsa_curve": {
    "type": "string",
    "description": "When `algorithm` is `ECDSA`, the name of the elliptic curve to use. Currently-supported values are: `P224`, `P256`, `P384`, `P521`. (default: `P224`).",
    "description_kind": "markdown",
    "optional": true,
    "computed": true
  },
  "id": {
    "type": "string",
    "description": "Unique identifier for this resource: hexadecimal representation of the SHA1 checksum of the resource.",
    "description_kind": "markdown",
    "computed": true
  },
  "private_key_openssh": {
    "type": "string",
    "description": "Private key data in [OpenSSH PEM (RFC 4716)](https://datatracker.ietf.org/doc/html/rfc4716) format.",
    "description_kind": "markdown",
    "computed": true,
    "sensitive": true
  },
  "private_key_pem": {
    "type": "string",
    "description": "Private key data in [PEM (RFC 1421)](https://datatracker.ietf.org/doc/html/rfc1421) format.",
    "description_kind": "markdown",
    "computed": true,
    "sensitive": true
  },
  "private_key_pem_pkcs8": {
    "type": "string",
    "description": "Private key data in [PKCS#8 PEM (RFC 5208)](https://datatracker.ietf.org/doc/html/rfc5208) format.",
    "description_kind": "markdown",
    "computed": true,
    "sensitive": true
  },
  "public_key_fingerprint_md5": {
    "type": "string",
    "description": "The fingerprint of the public key data in OpenSSH MD5 hash format, e.g. `aa:bb:cc:...`. Only available if the selected private key format is compatible, similarly to `public_key_openssh` and the [ECDSA P224 limitations](../../docs#limitations).",
    "description_kind": "markdown",
    "computed": true
  },
  "public_key_fingerprint_sha256": {
    "type": "string",
    "description": "The fingerprint of the public key data in OpenSSH SHA256 hash format, e.g. `SHA256:...`. Only available if the selected private key format is compatible, similarly to `public_key_openssh` and the [ECDSA P224 limitations](../../docs#limitations).",
    "description_kind": "markdown",
    "computed": true
  },
  "public_key_openssh": {
    "type": "string",
    "description": " The public key data in [\"Authorized Keys\"](https://www.ssh.com/academy/ssh/authorized_keys/openssh#format-of-the-authorized-keys-file) format. This is not populated for `ECDSA` with curve `P224`, as it is [not supported](../../docs#limitations). **NOTE**: the [underlying](https://pkg.go.dev/encoding/pem#Encode) [libraries](https://pkg.go.dev/golang.org/x/crypto/ssh#MarshalAuthorizedKey) that generate this value append a `\\n` at the end of the PEM. In case this disrupts your use case, we recommend using [`trimspace()`](https://www.terraform.io/language/functions/trimspace).",
    "description_kind": "markdown",
    "computed": true
  },
  "public_key_pem": {
    "type": "string",
    "description": "Public key data in [PEM (RFC 1421)](https://datatracker.ietf.org/doc/html/rfc1421) format. **NOTE**: the [underlying](https://pkg.go.dev/encoding/pem#Encode) [libraries](https://pkg.go.dev/golang.org/x/crypto/ssh#MarshalAuthorizedKey) that generate this value append a `\\n` at the end of the PEM. In case this disrupts your use case, we recommend using [`trimspace()`](https://www.terraform.io/language/functions/trimspace).",
    "description_kind": "markdown",
    "computed": true
  },
  "rsa_bits": {
    "type": "number",
    "description": "When `algorithm` is `RSA`, the size of the generated RSA key, in bits (default: `2048`).",
    "description_kind": "markdown",
    "optional": true,
    "computed": true
  }
}
```

</details>

<br>

The output lists each attribute with its type, a description, and flags. Reading the flags is the key skill. An attribute marked `required`, such as `algorithm`, must be set in the code. An attribute marked optional, such as `rsa_bits`, may be set. An attribute marked `computed` is filled in by the provider after creation, for example id, `public_key_openssh`, and the private key outputs, and these cannot be set by the user. An attribute that is both optional and computed, such as `rsa_bits` and `ecdsa_curve`, may be set, and if it is left out, the provider picks a default value, which is `2048` for `rsa_bits` and `P224` for `ecdsa_curve`. An attribute marked `sensitive`, such as `private_key_pem`, is hidden in the command output. The `type` tells what kind of value to supply, such as string, number, bool, list, or map. Nested blocks, which are not simple attributes, are under block.block_types.

<br>
<br>

**Writing main.tf**

```bash
#generate a new private key locally
resource "tls_private_key" "devops_rsa" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

#create the key pair in AWS using the public key
resource "aws_key_pair" "devops_key_pair" {
  key_name   = "devops-kp"
  public_key = tls_private_key.devops_rsa.public_key_openssh
}

#save the generated private key to a local file
resource "local_file" "private_key_pem" {
  content         = tls_private_key.devops_rsa.private_key_pem
  filename        = "/home/bob/devops-kp.pem"
  file_permission = "0400"
}
```

A resource block has the form resource "TYPE" "NAME" followed by braces. The **type**, such as `tls_private_key`, decides what is created, and its part before the first underscore tells which provider owns it, so `tls_` belongs to the **tls** provider, `aws_` to **aws**, and `local_` to **local**. The **name**, such as `devops_rsa`, is a label chosen by the author and used only inside the code. Together they form the address of the resource, for example `aws_key_pair.devops_key_pair`, which is used in references and in commands like `terraform state show`. The names must be unique per type. Inside the braces are arguments, which are the settings. Comments start with a hash character, and the code is free-form, so spacing is only for readability.

The three resources do three different jobs, and it matters that they are separate. The `tls_private_key` resource generates an RSA key pair in memory on the machine running Terraform. It does not contact AWS at all. The `aws_key_pair` resource takes only the public half and registers it in AWS, which, as the debug log shows, is done with the `ImportKeyPair` API call. Terraform cannot ask AWS to generate the key, as the CLI command `create-key-pair` does, so the key must be generated elsewhere and imported. The `local_file` resource writes the private half into a file on disk, with permission `0400`, which means that only the owner can read it, and nobody can write to it, as SSH requires for private keys.

The most important idea is the reference. The expression `tls_private_key.devops_rsa.public_key_openssh` has the form `TYPE.NAME.ATTRIBUTE`, and it reads an attribute of another resource. This does two things at once. It passes the value, and it also tells Terraform that `aws_key_pair` depends on `tls_private_key`, so the key must be created first. This is called an **implicit dependency**, and Terraform builds an ordering graph from all such references. No explicit ordering instructions are needed. For unusual cases where no value is passed but the order still matters, a `depends_on` argument adds an **explicit dependency**.

Two details in the code are worth noting. The providers **tls** and **local** are not declared in any `required_providers` block, and Terraform infers them from the resource type prefixes. The debug log shows this as adding implicit provider configuration for `registry.terraform.io/hashicorp/tls`, implied first by `tls_private_key.devops_rsa`. This works, but the versions are then unpinned, which is improved in the extra points below. Also, in some versions of this lab code the value `4096` is written as a string with quotation marks. Terraform converts it to a number automatically, because the attribute type is number, but writing it without quotation marks is cleaner.

<br>
<br>

**Adding Providers After Changing the Code**

After `main.tf` was written, running the schema command for tls gave an error.

```bash
Error: Inconsistent dependency lock file
  - provider registry.terraform.io/hashicorp/local: required by this configuration but no version is selected
  - provider registry.terraform.io/hashicorp/tls: required by this configuration but no version is selected
To update the locked dependency selections to match a changed configuration, run: terraform init -upgrade
```

The lock file knew only about aws, while the code now needs tls and local too. Running init again fixes it.

```bash
TF_LOG=debug terraform init -upgrade
```

<br>
<details>

<summary>Output</summary>

```bash
bob@iac-server ~/terraform via 💠 default ➜  TF_LOG=debug terraform init -upgrade
2026-12-15T02:19:57.920Z [INFO]  Terraform version: 1.11.0
2026-12-15T02:19:57.920Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-15T02:19:57.920Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-15T02:19:57.920Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-15T02:19:57.920Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-15T02:19:57.920Z [INFO]  Go runtime version: go1.23.3
2026-12-15T02:19:57.920Z [INFO]  CLI args: []string{"terraform", "init", "-upgrade"}
2026-12-15T02:19:57.920Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-15T02:19:57.920Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-15T02:19:57.920Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-15T02:19:57.920Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-15T02:19:57.920Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-15T02:19:57.920Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-15T02:19:57.920Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-15T02:19:57.920Z [INFO]  CLI command args: []string{"init", "-upgrade"}
Initializing the backend...
2026-12-15T02:19:58.284Z [DEBUG] checking for provisioner in "."
2026-12-15T02:19:58.286Z [DEBUG] checking for provisioner in "/usr/bin"
Initializing provider plugins...
- Finding hashicorp/aws versions matching "5.91.0"...
2026-12-15T02:19:58.286Z [DEBUG] Service discovery for registry.terraform.io at https://registry.terraform.io/.well-known/terraform.json
2026-12-15T02:19:58.375Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/aws/versions
- Finding latest version of hashicorp/tls...
2026-12-15T02:19:58.450Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/tls/versions
- Finding latest version of hashicorp/local...
2026-12-15T02:19:58.462Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/local/versions
- Using previously-installed hashicorp/aws v5.91.0
2026-12-15T02:19:58.835Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/tls/4.4.2/download/linux/amd64
2026-12-15T02:19:58.847Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-tls/4.4.2/terraform-provider-tls_4.4.2_SHA256SUMS
2026-12-15T02:19:59.007Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-tls/4.4.2/terraform-provider-tls_4.4.2_SHA256SUMS.72D7468F.sig
- Installing hashicorp/tls v4.4.2...
2026-12-15T02:19:59.349Z [DEBUG] Provider signed by 34365D9472D7468F HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
2026-12-15T02:19:59.351Z [WARN]  expired openpgp key from HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
- Installed hashicorp/tls v4.4.2 (signed by HashiCorp)
2026-12-15T02:19:59.446Z [DEBUG] GET https://registry.terraform.io/v1/providers/hashicorp/local/2.9.1/download/linux/amd64
2026-12-15T02:19:59.493Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-local/2.9.1/terraform-provider-local_2.9.1_SHA256SUMS
2026-12-15T02:19:59.641Z [DEBUG] GET https://releases.hashicorp.com/terraform-provider-local/2.9.1/terraform-provider-local_2.9.1_SHA256SUMS.72D7468F.sig
- Installing hashicorp/local v2.9.1...
2026-12-15T02:20:00.013Z [DEBUG] Provider signed by 34365D9472D7468F HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
2026-12-15T02:20:00.015Z [WARN]  expired openpgp key from HashiCorp Security (hashicorp.com/security) <security@hashicorp.com>
- Installed hashicorp/local v2.9.1 (signed by HashiCorp)
Terraform has made some changes to the provider dependency selections recorded
in the .terraform.lock.hcl file. Review those changes and commit them to your
version control system if they represent changes you intended to make.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.

bob@iac-server ~/terraform via 💠 default ➜ 


as we can see some of the providers it downloaded automatically, 

bob@iac-server ~/terraform via 💠 default ➜  tree -fpa
[drwxr-xr-x]  .
├── [drwxr-xr-x]  ./.terraform
│   └── [drwxr-xr-x]  ./.terraform/providers
│       └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io
│           └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp
│               ├── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/aws
│               │   └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0
│               │       └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64
│               │           ├── [-rw-r--r--]  ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/LICENSE.txt
│               │           └── [-rwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
│               ├── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/local
│               │   └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1
│               │       └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64
│               │           ├── [-rw-r--r--]  ./.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/LICENSE.txt
│               │           └── [-rwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
│               └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/tls
│                   └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2
│                       └── [drwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64
│                           ├── [-rw-r--r--]  ./.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/LICENSE.txt
│                           └── [-rwxr-xr-x]  ./.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
├── [-rw-r--r--]  ./.terraform.lock.hcl
├── [-rw-rw-r--]  ./README.MD
├── [-rw-r--r--]  ./main.tf
└── [-rw-rw-r--]  ./provider.tf

13 directories, 10 files
```

</details>
<br>

The log shows Using previously-installed `hashicorp/aws v5.91.0` for the provider that is already present and pinned, and Finding latest version of `hashicorp/tls` and Finding latest version of `hashicorp/local` for the new ones, because they had no version constraint. It then downloads `tls 4.4.2` and `local 2.9.1` through the same registry and checksum steps as before, and adds them to the lock file with the message that Terraform has made some changes to the provider dependency selections. The tree now shows three provider folders under `.terraform/providers/registry.terraform.io/hashicorp/`. A plain `terraform init` would also have installed the two new providers, because they were missing from the lock file. The `-upgrade` flag has a wider meaning, which is to ignore the lock file for already locked providers and choose the newest version allowed by the constraints, so it should be used deliberately.

<br>
<br>

**What terraform validate Does Internally**

```bash
TF_LOG=debug terraform validate
```

<br>

<details>

<summary>Output</summary>

```bash
bob@iac-server ~/terraform via 💠 default ➜  TF_LOG=debug terraform validate
2026-12-15T02:24:56.318Z [INFO]  Terraform version: 1.11.0
2026-12-15T02:24:56.318Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-15T02:24:56.318Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-15T02:24:56.318Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-15T02:24:56.318Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-15T02:24:56.318Z [INFO]  Go runtime version: go1.23.3
2026-12-15T02:24:56.318Z [INFO]  CLI args: []string{"terraform", "validate"}
2026-12-15T02:24:56.318Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-15T02:24:56.318Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-15T02:24:56.318Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-15T02:24:56.318Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-15T02:24:56.318Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-15T02:24:56.318Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-15T02:24:56.318Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-15T02:24:56.319Z [INFO]  CLI command args: []string{"validate"}
2026-12-15T02:24:56.699Z [DEBUG] checking for provisioner in "."
2026-12-15T02:24:56.700Z [DEBUG] checking for provisioner in "/usr/bin"
2026-12-15T02:24:56.701Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:56.701Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:56.711Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:24:56.711Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=23621
2026-12-15T02:24:56.711Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:24:56.768Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:24:56.768Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:24:56.800Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:56.800Z
2026-12-15T02:24:56.811Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:56.811Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin985084378 network=unix timestamp=2026-12-15T02:24:56.811Z
2026-12-15T02:24:57.765Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:57.780Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=23621
2026-12-15T02:24:57.780Z [DEBUG] provider: plugin exited
2026-12-15T02:24:57.780Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:57.780Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:57.784Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:24:57.784Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=23681
2026-12-15T02:24:57.784Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:24:57.788Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:57.788Z
2026-12-15T02:24:57.797Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: address=/tmp/plugin2210870738 network=unix timestamp=2026-12-15T02:24:57.797Z
2026-12-15T02:24:57.797Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:57.807Z [DEBUG] No provider meta schema returned
2026-12-15T02:24:57.808Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:57.809Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=23681
2026-12-15T02:24:57.809Z [DEBUG] provider: plugin exited
2026-12-15T02:24:57.809Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:57.809Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:57.812Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:24:57.813Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=23693
2026-12-15T02:24:57.813Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:24:57.817Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:57.817Z
2026-12-15T02:24:57.828Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin2488484621 network=unix timestamp=2026-12-15T02:24:57.828Z
2026-12-15T02:24:57.828Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:57.837Z [DEBUG] No provider meta schema returned
2026-12-15T02:24:57.838Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:57.839Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=23693
2026-12-15T02:24:57.839Z [DEBUG] provider: plugin exited
2026-12-15T02:24:57.839Z [DEBUG] Building and walking validate graph
2026-12-15T02:24:57.839Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem
2026-12-15T02:24:57.839Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa
2026-12-15T02:24:57.839Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:24:57.839Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:24:57.839Z [DEBUG] ProviderTransformer: "local_file.private_key_pem" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:24:57.839Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:24:57.839Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: [tls_private_key.devops_rsa]
2026-12-15T02:24:57.839Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:24:57.839Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: [tls_private_key.devops_rsa]
2026-12-15T02:24:57.839Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:24:57.839Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:24:57.840Z [DEBUG] Starting graph walk: walkValidate
2026-12-15T02:24:57.840Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:57.840Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:57.844Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:24:57.844Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=23707
2026-12-15T02:24:57.844Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:24:57.905Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:24:57.905Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:24:57.955Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:57.955Z
2026-12-15T02:24:57.966Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:57.966Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin4108870437 network=unix timestamp=2026-12-15T02:24:57.966Z
2026-12-15T02:24:57.972Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:57.972Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:57.977Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:24:57.977Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=23726
2026-12-15T02:24:57.977Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:24:57.981Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:57.981Z
2026-12-15T02:24:57.991Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:57.991Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin1257331060 network=unix timestamp=2026-12-15T02:24:57.991Z
2026-12-15T02:24:57.999Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:57.999Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:58.003Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:24:58.003Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=23735
2026-12-15T02:24:58.003Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:24:58.006Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:58.006Z
2026-12-15T02:24:58.016Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: address=/tmp/plugin563240022 network=unix timestamp=2026-12-15T02:24:58.016Z
2026-12-15T02:24:58.016Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:58.026Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:58.054Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=23726
2026-12-15T02:24:58.054Z [DEBUG] provider: plugin exited
2026-12-15T02:24:58.055Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:58.056Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=23735
2026-12-15T02:24:58.056Z [DEBUG] provider: plugin exited
2026-12-15T02:24:59.773Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:59.785Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=23707
2026-12-15T02:24:59.785Z [DEBUG] provider: plugin exited
Success! The configuration is valid.


```

</details>

<br>

Validate checks the code for correctness without contacting any real infrastructure and without reading the state. The debug log shows these steps. Terraform reads the .tf files and then starts each provider as a separate program, with a line like starting plugin: `path=.terraform/providers/.../terraform-provider-aws_v5.91.0_x5` and then plugin started with a process ID. Terraform core and providers are separate processes that talk over gRPC, a remote procedure call protocol, through a local unix socket. The lines about automatic mTLS mean that the two sides encrypt and authenticate that conversation with temporary certificates, and using plugin: version=5 is the protocol version. The line plugin address: `/tmp/plugin985084378 network=unix` is that socket.

In this first round, Terraform asks each provider for its schema, the list of resource types and their allowed arguments. When the answer is received, the provider is shut down, and the lines received EOF, stopping recv loop and plugin process exited are the normal sign of that shutdown, not errors. The line No provider meta schema returned for local and tls is also harmless, because those providers have no extra metadata.

Next comes Building and walking validate graph. The log lines named `ProviderTransformer` say which provider each resource needs, for example `tls_private_key.devops_rsa` needs provider `tls`, and `aws_key_pair.devops_key_pair` needs provider `aws`. The lines named `ReferenceTransformer` show the dependencies found from references, for example `aws_key_pair.devops_key_pair` references `tls_private_key.devops_rsa`, and `local_file.private_key_pem` references `tls_private_key.devops_rsa`, while the tls resource references nothing. These are exactly the implicit dependencies created by the reference expressions in the code. A transformer is a step that adds nodes and edges to the dependency graph.

Then Starting graph walk: `walkValidate` visits each node and calls the provider's validation function for each resource, which checks that all required arguments are present, that no unknown arguments exist, that types match, and that references point to resources that exist. The providers are started again for that purpose and stopped after. At the end comes Success! The configuration is valid. Because nothing is created and nothing is read from AWS, validate cannot detect problems that only the real service knows, such as a key name that already exists.

<br>
<br>

**What terraform plan Does Internally**

```bash
TF_LOG=debug terraform plan
```

<br>

<details>

<summary>Output</summary>

```bash
bob@iac-server ~/terraform via 💠 default ➜  TF_LOG=debug terraform plan
2026-12-15T02:23:59.645Z [INFO]  Terraform version: 1.11.0
2026-12-15T02:23:59.645Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-15T02:23:59.645Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-15T02:23:59.645Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-15T02:23:59.645Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-15T02:23:59.645Z [INFO]  Go runtime version: go1.23.3
2026-12-15T02:23:59.645Z [INFO]  CLI args: []string{"terraform", "plan"}
2026-12-15T02:23:59.645Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-15T02:23:59.645Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-15T02:23:59.645Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-15T02:23:59.645Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-15T02:23:59.645Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-15T02:23:59.645Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-15T02:23:59.645Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-15T02:23:59.646Z [INFO]  CLI command args: []string{"plan"}
2026-12-15T02:24:00.029Z [DEBUG] checking for provisioner in "."
2026-12-15T02:24:00.031Z [DEBUG] checking for provisioner in "/usr/bin"
2026-12-15T02:24:00.032Z [INFO]  backend/local: starting Plan operation
2026-12-15T02:24:00.032Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:00.032Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:00.042Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:24:00.042Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=22092
2026-12-15T02:24:00.042Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:24:00.100Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:24:00.100Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:24:00.127Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:00.127Z
2026-12-15T02:24:00.159Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: network=unix address=/tmp/plugin1600617736 timestamp=2026-12-15T02:24:00.159Z
2026-12-15T02:24:00.159Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:01.105Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:01.120Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=22092
2026-12-15T02:24:01.120Z [DEBUG] provider: plugin exited
2026-12-15T02:24:01.120Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:01.120Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:01.123Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:24:01.124Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=22168
2026-12-15T02:24:01.124Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:24:01.128Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:01.128Z
2026-12-15T02:24:01.137Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:01.137Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: address=/tmp/plugin880305958 network=unix timestamp=2026-12-15T02:24:01.137Z
2026-12-15T02:24:01.147Z [DEBUG] No provider meta schema returned
2026-12-15T02:24:01.147Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:01.148Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=22168
2026-12-15T02:24:01.148Z [DEBUG] provider: plugin exited
2026-12-15T02:24:01.148Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:01.148Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:01.151Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:24:01.152Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=22182
2026-12-15T02:24:01.152Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:24:01.155Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:01.155Z
2026-12-15T02:24:01.166Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:01.166Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin3371074071 network=unix timestamp=2026-12-15T02:24:01.166Z
2026-12-15T02:24:01.176Z [DEBUG] No provider meta schema returned
2026-12-15T02:24:01.176Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:01.177Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=22182
2026-12-15T02:24:01.177Z [DEBUG] provider: plugin exited
2026-12-15T02:24:01.177Z [DEBUG] Building and walking validate graph
2026-12-15T02:24:01.177Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa
2026-12-15T02:24:01.177Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem
2026-12-15T02:24:01.177Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:24:01.177Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:24:01.177Z [DEBUG] ProviderTransformer: "local_file.private_key_pem" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:24:01.178Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:24:01.178Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:24:01.178Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:24:01.178Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: [tls_private_key.devops_rsa]
2026-12-15T02:24:01.178Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: [tls_private_key.devops_rsa]
2026-12-15T02:24:01.178Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:24:01.178Z [DEBUG] Starting graph walk: walkValidate
2026-12-15T02:24:01.178Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:01.178Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:01.182Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:24:01.182Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=22195
2026-12-15T02:24:01.182Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:24:01.185Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:01.185Z
2026-12-15T02:24:01.195Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:01.195Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin2565960125 network=unix timestamp=2026-12-15T02:24:01.195Z
2026-12-15T02:24:01.203Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:01.203Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:01.207Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:24:01.207Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=22205
2026-12-15T02:24:01.207Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:24:01.211Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:01.211Z
2026-12-15T02:24:01.220Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:01.220Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: address=/tmp/plugin1379268647 network=unix timestamp=2026-12-15T02:24:01.220Z
2026-12-15T02:24:01.227Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:01.227Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:01.230Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:24:01.231Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=22217
2026-12-15T02:24:01.231Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:24:01.287Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:24:01.287Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:24:01.312Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:01.312Z
2026-12-15T02:24:01.322Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:01.322Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin1803726900 network=unix timestamp=2026-12-15T02:24:01.322Z
2026-12-15T02:24:01.355Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:01.357Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=22195
2026-12-15T02:24:01.357Z [DEBUG] provider: plugin exited
2026-12-15T02:24:01.359Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:01.361Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=22205
2026-12-15T02:24:01.361Z [DEBUG] provider: plugin exited
2026-12-15T02:24:03.109Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:03.120Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=22217
2026-12-15T02:24:03.121Z [DEBUG] provider: plugin exited
2026-12-15T02:24:03.121Z [INFO]  backend/local: plan calling Plan
2026-12-15T02:24:03.121Z [DEBUG] Building and walking plan graph for NormalMode
2026-12-15T02:24:03.121Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem (expand)
2026-12-15T02:24:03.121Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa (expand)
2026-12-15T02:24:03.121Z [DEBUG] ProviderTransformer: "local_file.private_key_pem (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:24:03.121Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:24:03.121Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:24:03.121Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:24:03.121Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:24:03.121Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:24:03.121Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa (expand)" references: []
2026-12-15T02:24:03.121Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair (expand)" references: [tls_private_key.devops_rsa (expand)]
2026-12-15T02:24:03.121Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem (expand)" references: [tls_private_key.devops_rsa (expand)]
2026-12-15T02:24:03.122Z [DEBUG] Starting graph walk: walkPlan
2026-12-15T02:24:03.122Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:03.122Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:03.126Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:24:03.127Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=22262
2026-12-15T02:24:03.127Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:24:03.130Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:03.130Z
2026-12-15T02:24:03.140Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:03.140Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: address=/tmp/plugin537459548 network=unix timestamp=2026-12-15T02:24:03.139Z
2026-12-15T02:24:03.160Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:03.160Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:03.163Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:24:03.164Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=22287
2026-12-15T02:24:03.164Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:24:03.168Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:03.167Z
2026-12-15T02:24:03.183Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:03.183Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin809767717 network=unix timestamp=2026-12-15T02:24:03.183Z
2026-12-15T02:24:03.191Z [DEBUG] created provider logger: level=debug
2026-12-15T02:24:03.191Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:24:03.194Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:24:03.195Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=22306
2026-12-15T02:24:03.195Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:24:03.254Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:24:03.254Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:24:03.287Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:24:03.287Z
2026-12-15T02:24:03.298Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:24:03.298Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin2522809172 network=unix timestamp=2026-12-15T02:24:03.298Z
2026-12-15T02:24:03.307Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Configuring provider: @module=tls tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=e7e68763-9c9d-dc7a-389e-70034db6df5d tf_rpc=Configure @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/provider.go:109 timestamp=2026-12-15T02:24:03.307Z
2026-12-15T02:24:03.307Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: No proxy configuration detected: using provider defaults: @module=tls tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=e7e68763-9c9d-dc7a-389e-70034db6df5d tf_rpc=Configure @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/provider.go:126 timestamp=2026-12-15T02:24:03.307Z
2026-12-15T02:24:03.307Z [DEBUG] Resource instance state not found for node "tls_private_key.devops_rsa", instance tls_private_key.devops_rsa
2026-12-15T02:24:03.307Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:24:03.307Z [DEBUG] refresh: tls_private_key.devops_rsa: no state, so not refreshing
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Marking Computed attributes with null configuration values as unknown (known after apply) in the plan to prevent potential Terraform errors: tf_resource_type=tls_private_key @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:250 timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"public_key_openssh\")" tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_resource_type=tls_private_key tf_rpc=PlanResourceChange @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_resource_type=tls_private_key tf_rpc=PlanResourceChange tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"private_key_openssh\")" timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 tf_rpc=PlanResourceChange @module=sdk.framework tf_attribute_path="AttributeName(\"private_key_pem\")" tf_resource_type=tls_private_key timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"id\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 tf_resource_type=tls_private_key tf_rpc=PlanResourceChange timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_fingerprint_sha256\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_resource_type=tls_private_key tf_rpc=PlanResourceChange timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_provider_addr=registry.terraform.io/hashicorp/tls @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_pem\")" tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 tf_resource_type=tls_private_key tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"private_key_pem_pkcs8\")" tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.308Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=98e416a3-2f27-4354-7766-019f9b605564 tf_resource_type=tls_private_key @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_fingerprint_md5\")" tf_rpc=PlanResourceChange timestamp=2026-12-15T02:24:03.308Z
2026-12-15T02:24:03.309Z [DEBUG] Resource instance state not found for node "local_file.private_key_pem", instance local_file.private_key_pem
2026-12-15T02:24:03.309Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: []
2026-12-15T02:24:03.309Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:03.311Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=22287
2026-12-15T02:24:03.311Z [DEBUG] provider: plugin exited
2026-12-15T02:24:03.311Z [DEBUG] refresh: local_file.private_key_pem: no state, so not refreshing
2026-12-15T02:24:03.312Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Marking Computed attributes with null configuration values as unknown (known after apply) in the plan to prevent potential Terraform errors: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:250 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 tf_resource_type=local_file tf_rpc=PlanResourceChange timestamp=2026-12-15T02:24:03.312Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"content_sha1\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 timestamp=2026-12-15T02:24:03.312Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"content_base64sha256\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 tf_resource_type=local_file tf_rpc=PlanResourceChange timestamp=2026-12-15T02:24:03.313Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_resource_type=local_file @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"id\")" tf_rpc=PlanResourceChange tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 timestamp=2026-12-15T02:24:03.313Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 tf_resource_type=local_file tf_rpc=PlanResourceChange tf_attribute_path="AttributeName(\"content_base64sha512\")" timestamp=2026-12-15T02:24:03.313Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_attribute_path="AttributeName(\"content_sha256\")" tf_resource_type=local_file @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 tf_rpc=PlanResourceChange timestamp=2026-12-15T02:24:03.313Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"content_sha512\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_resource_type=local_file timestamp=2026-12-15T02:24:03.313Z
2026-12-15T02:24:03.313Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"content_md5\")" tf_req_id=0704d28f-b5f0-0997-0d97-bcf94ddd9cd6 tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file timestamp=2026-12-15T02:24:03.313Z
2026-12-15T02:24:03.314Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:03.315Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=22262
2026-12-15T02:24:03.315Z [DEBUG] provider: plugin exited
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Configuring Terraform AWS Provider: @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f tf_rpc=ConfigureProvider tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:144 timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Resolving credentials provider: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f tf_rpc=ConfigureProvider timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f tf_rpc=ConfigureProvider timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving credentials: tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: Retrieved credentials: tf_aws.credentials_source="SharedConfigCredentials: /home/bob/.aws/credentials" tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f tf_rpc=ConfigureProvider tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:39 @module=aws.aws-base timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Creating AWS SDK v1 session: @module=aws tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:168 tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.104Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving AWS account details: tf_rpc=ConfigureProvider @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=fd362d18-d2e3-40cd-b0df-f53b6c2af68f @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:183 timestamp=2026-12-15T02:24:05.104Z
2026-12-15T02:24:05.109Z [DEBUG] Resource instance state not found for node "aws_key_pair.devops_key_pair", instance aws_key_pair.devops_key_pair
2026-12-15T02:24:05.109Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: []
2026-12-15T02:24:05.109Z [DEBUG] refresh: aws_key_pair.devops_key_pair: no state, so not refreshing
2026-12-15T02:24:05.118Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:24:05.131Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=22306
2026-12-15T02:24:05.131Z [DEBUG] provider: plugin exited
2026-12-15T02:24:05.131Z [DEBUG] building apply graph to check for errors
2026-12-15T02:24:05.132Z [DEBUG] Resource state not found for node "tls_private_key.devops_rsa", instance tls_private_key.devops_rsa
2026-12-15T02:24:05.132Z [DEBUG] Resource state not found for node "local_file.private_key_pem", instance local_file.private_key_pem
2026-12-15T02:24:05.132Z [DEBUG] Resource state not found for node "aws_key_pair.devops_key_pair", instance aws_key_pair.devops_key_pair
2026-12-15T02:24:05.132Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa
2026-12-15T02:24:05.132Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem
2026-12-15T02:24:05.132Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:24:05.132Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:24:05.132Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:24:05.132Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:24:05.132Z [DEBUG] ProviderTransformer: "local_file.private_key_pem (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:24:05.132Z [DEBUG] ProviderTransformer: "local_file.private_key_pem" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair (expand)" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem (expand)" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa (expand)" references: []
2026-12-15T02:24:05.132Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:24:05.132Z [INFO]  backend/local: plan operation completed

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_key_pair.devops_key_pair will be created
  + resource "aws_key_pair" "devops_key_pair" {
      + arn             = (known after apply)
      + fingerprint     = (known after apply)
      + id              = (known after apply)
      + key_name        = "devops-kp"
      + key_name_prefix = (known after apply)
      + key_pair_id     = (known after apply)
      + key_type        = (known after apply)
      + public_key      = (known after apply)
      + tags_all        = (known after apply)
    }

  # local_file.private_key_pem will be created
  + resource "local_file" "private_key_pem" {
      + content              = (sensitive value)
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0400"
      + filename             = "/home/bob/devops-kp.pem"
      + id                   = (known after apply)
    }

  # tls_private_key.devops_rsa will be created
  + resource "tls_private_key" "devops_rsa" {
      + algorithm                     = "RSA"
      + ecdsa_curve                   = "P224"
      + id                            = (known after apply)
      + private_key_openssh           = (sensitive value)
      + private_key_pem               = (sensitive value)
      + private_key_pem_pkcs8         = (sensitive value)
      + public_key_fingerprint_md5    = (known after apply)
      + public_key_fingerprint_sha256 = (known after apply)
      + public_key_openssh            = (known after apply)
      + public_key_pem                = (known after apply)
      + rsa_bits                      = 4096
    }

Plan: 3 to add, 0 to change, 0 to destroy.

───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.


```

</details>

<br>

Plan shows what would change without changing anything. The log shows these phases. First comes backend/local: starting Plan operation. The backend is the component that decides where state is stored, and the default local backend uses the file terraform.tfstate. Plan begins by loading the provider schemas and runs the validation walk again, because a plan always validates first, which is why the Building and walking validate graph lines appear again.

Then comes backend/local: plan calling Plan and Building and walking plan graph for NormalMode. The nodes now have the suffix (expand), such as aws_key_pair.devops_key_pair (expand). Expansion is the step that turns one resource block into its actual instances, which matters when count or for_each creates several copies. Here each block expands to one instance. The graph walk is called walkPlan.

For each resource, Terraform looks for an existing record in the state, and the log says Resource instance state not found for node "tls_private_key.devops_rsa" and then refresh: ... no state, so not refreshing. Normally, the refresh step reads the real object from the provider to detect drift, which means changes made outside Terraform. With no state yet, there is nothing to refresh.

Then Terraform calls each provider with PlanResourceChange, which means here is the configuration and the current state, so what should the new state be. In the log the tls provider says Marking Computed attributes with null configuration values as unknown (known after apply), followed by one line for each such attribute, such as public_key_openssh, private_key_pem, private_key_pem_pkcs8, public_key_fingerprint_md5, public_key_fingerprint_sha256, public_key_pem, and id. This is the origin of the text (known after apply) in the plan output. These are values the provider can only know after it actually generates the key, so the plan marks them as unknown. The same thing is done for the local_file checksums, namely content_md5, content_sha1, content_sha256, content_sha512, and the base64 variants. This also explains why aws_key_pair.public_key shows as known after apply, since its value comes from a resource that does not exist yet.

For the AWS provider, the log shows ConfigureProvider and the credential lookup. It says Resolving credentials provider and Retrieved credentials with tf_aws.credentials_source="SharedConfigCredentials: /home/bob/.aws/credentials", so the provider found its credentials in the shared credentials file, which is the file created by aws configure. Then Retrieving AWS account details appears, and since skip_requesting_account_id is set, nothing is called. Notice that planning an AWS resource needs the provider configured, but no API call that creates anything happens.

Next, the line building apply graph to check for errors shows that plan also builds the apply graph, to catch problems such as dependency cycles early. Then comes the printed plan.

```bash
Terraform will perform the following actions:

  # aws_key_pair.devops_key_pair will be created
  + resource "aws_key_pair" "devops_key_pair" {
      + fingerprint = (known after apply)
      + key_name    = "devops-kp"
      + public_key  = (known after apply)
      ...
    }
Plan: 3 to add, 0 to change, 0 to destroy.
```

The symbols are + for create, - for destroy, ~ for update in place, and -/+ for destroy and recreate. A value shown as (sensitive value) is hidden because the provider marks it sensitive, such as the private key content. The summary line counts the actions. Terraform also prints a note that the plan was not saved with the -out option, so apply may differ from this preview if something changes in between. To make the apply exactly match a reviewed plan, save it.

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

An apply of a saved plan runs without asking for confirmation. The saved plan file can contain sensitive values and should be treated as a secret.

<br>
<br>

**What terraform apply Does Internally**

```bash
TF_LOG=debug terraform apply
```

<br>

<details>

<summary>Output</summary>

```bash
ob@iac-server ~/terraform via 💠 default ➜  TF_LOG=debug terraform apply
2026-12-15T02:26:27.666Z [INFO]  Terraform version: 1.11.0
2026-12-15T02:26:27.666Z [DEBUG] using github.com/hashicorp/go-tfe v1.70.0
2026-12-15T02:26:27.666Z [DEBUG] using github.com/hashicorp/hcl/v2 v2.23.0
2026-12-15T02:26:27.666Z [DEBUG] using github.com/hashicorp/terraform-svchost v0.1.1
2026-12-15T02:26:27.666Z [DEBUG] using github.com/zclconf/go-cty v1.16.0
2026-12-15T02:26:27.666Z [INFO]  Go runtime version: go1.23.3
2026-12-15T02:26:27.666Z [INFO]  CLI args: []string{"terraform", "apply"}
2026-12-15T02:26:27.666Z [DEBUG] Attempting to open CLI config file: /home/bob/.terraformrc
2026-12-15T02:26:27.666Z [DEBUG] File doesn't exist, but doesn't need to. Ignoring.
2026-12-15T02:26:27.666Z [DEBUG] ignoring non-existing provider search directory terraform.d/plugins
2026-12-15T02:26:27.666Z [DEBUG] ignoring non-existing provider search directory /home/bob/.terraform.d/plugins
2026-12-15T02:26:27.666Z [DEBUG] ignoring non-existing provider search directory /home/bob/.local/share/terraform/plugins
2026-12-15T02:26:27.666Z [DEBUG] ignoring non-existing provider search directory /usr/local/share/terraform/plugins
2026-12-15T02:26:27.666Z [DEBUG] ignoring non-existing provider search directory /usr/share/terraform/plugins
2026-12-15T02:26:27.667Z [INFO]  CLI command args: []string{"apply"}
2026-12-15T02:26:28.056Z [DEBUG] checking for provisioner in "."
2026-12-15T02:26:28.057Z [DEBUG] checking for provisioner in "/usr/bin"
2026-12-15T02:26:28.058Z [INFO]  backend/local: starting Apply operation
2026-12-15T02:26:28.059Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:28.059Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:28.069Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:26:28.069Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=25665
2026-12-15T02:26:28.069Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:26:28.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:26:28.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:26:28.186Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:28.186Z
2026-12-15T02:26:28.197Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:28.197Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin1163007647 network=unix timestamp=2026-12-15T02:26:28.197Z
2026-12-15T02:26:29.127Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:29.143Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=25665
2026-12-15T02:26:29.143Z [DEBUG] provider: plugin exited
2026-12-15T02:26:29.143Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:29.143Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:29.147Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:26:29.147Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=25722
2026-12-15T02:26:29.147Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:26:29.151Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:29.151Z
2026-12-15T02:26:29.160Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:29.160Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: network=unix address=/tmp/plugin375027064 timestamp=2026-12-15T02:26:29.160Z
2026-12-15T02:26:29.190Z [DEBUG] No provider meta schema returned
2026-12-15T02:26:29.190Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:29.192Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=25722
2026-12-15T02:26:29.192Z [DEBUG] provider: plugin exited
2026-12-15T02:26:29.192Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:29.192Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:29.195Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:26:29.195Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=25735
2026-12-15T02:26:29.195Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:26:29.199Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:29.199Z
2026-12-15T02:26:29.210Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:29.210Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin3916088416 network=unix timestamp=2026-12-15T02:26:29.210Z
2026-12-15T02:26:29.220Z [DEBUG] No provider meta schema returned
2026-12-15T02:26:29.221Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:29.222Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=25735
2026-12-15T02:26:29.222Z [DEBUG] provider: plugin exited
2026-12-15T02:26:29.222Z [DEBUG] Building and walking validate graph
2026-12-15T02:26:29.222Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa
2026-12-15T02:26:29.222Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem
2026-12-15T02:26:29.222Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:26:29.222Z [DEBUG] ProviderTransformer: "local_file.private_key_pem" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:26:29.222Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa" (*terraform.NodeValidatableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:26:29.222Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:26:29.222Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: [tls_private_key.devops_rsa]
2026-12-15T02:26:29.222Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: [tls_private_key.devops_rsa]
2026-12-15T02:26:29.222Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:26:29.222Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:26:29.222Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:26:29.222Z [DEBUG] Starting graph walk: walkValidate
2026-12-15T02:26:29.223Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:29.223Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:29.226Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:26:29.226Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=25748
2026-12-15T02:26:29.226Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:26:29.230Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:29.229Z
2026-12-15T02:26:29.239Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:29.239Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin98741275 network=unix timestamp=2026-12-15T02:26:29.239Z
2026-12-15T02:26:29.248Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:29.248Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:29.251Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:26:29.252Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=25756
2026-12-15T02:26:29.252Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:26:29.255Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:29.255Z
2026-12-15T02:26:29.265Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:29.265Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: network=unix address=/tmp/plugin2239390638 timestamp=2026-12-15T02:26:29.265Z
2026-12-15T02:26:29.272Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:29.272Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:29.276Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:26:29.276Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=25765
2026-12-15T02:26:29.276Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:26:29.332Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:26:29.332Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:26:29.385Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:29.385Z
2026-12-15T02:26:29.395Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:29.395Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin283503511 network=unix timestamp=2026-12-15T02:26:29.395Z
2026-12-15T02:26:29.403Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:29.405Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=25748
2026-12-15T02:26:29.405Z [DEBUG] provider: plugin exited
2026-12-15T02:26:29.405Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:29.406Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=25756
2026-12-15T02:26:29.406Z [DEBUG] provider: plugin exited
2026-12-15T02:26:31.188Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:31.198Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=25765
2026-12-15T02:26:31.199Z [DEBUG] provider: plugin exited
2026-12-15T02:26:31.199Z [INFO]  backend/local: apply calling Plan
2026-12-15T02:26:31.199Z [DEBUG] Building and walking plan graph for NormalMode
2026-12-15T02:26:31.199Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem (expand)
2026-12-15T02:26:31.199Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa (expand)
2026-12-15T02:26:31.199Z [DEBUG] ProviderTransformer: "local_file.private_key_pem (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:26:31.199Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:26:31.199Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair (expand)" (*terraform.nodeExpandPlannableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:26:31.199Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa (expand)" references: []
2026-12-15T02:26:31.199Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:26:31.199Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:26:31.199Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:26:31.199Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair (expand)" references: [tls_private_key.devops_rsa (expand)]
2026-12-15T02:26:31.199Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem (expand)" references: [tls_private_key.devops_rsa (expand)]
2026-12-15T02:26:31.199Z [DEBUG] Starting graph walk: walkPlan
2026-12-15T02:26:31.200Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:31.200Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:31.204Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:26:31.204Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=25833
2026-12-15T02:26:31.204Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:26:31.207Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:31.207Z
2026-12-15T02:26:31.217Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:31.217Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: address=/tmp/plugin2824738736 network=unix timestamp=2026-12-15T02:26:31.217Z
2026-12-15T02:26:31.225Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:31.225Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:31.229Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:26:31.229Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=25846
2026-12-15T02:26:31.229Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:26:31.290Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:26:31.290Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:26:31.316Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:31.316Z
2026-12-15T02:26:31.326Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:31.326Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin3391652377 network=unix timestamp=2026-12-15T02:26:31.326Z
2026-12-15T02:26:31.333Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:31.333Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:31.333Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Configuring provider: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=d82cbcd7-07f5-69f4-e9d6-7f0e4bc95b93 tf_rpc=Configure @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/provider.go:109 @module=tls timestamp=2026-12-15T02:26:31.333Z
2026-12-15T02:26:31.333Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: No proxy configuration detected: using provider defaults: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=d82cbcd7-07f5-69f4-e9d6-7f0e4bc95b93 tf_rpc=Configure @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/provider.go:126 @module=tls timestamp=2026-12-15T02:26:31.333Z
2026-12-15T02:26:31.334Z [DEBUG] Resource instance state not found for node "tls_private_key.devops_rsa", instance tls_private_key.devops_rsa
2026-12-15T02:26:31.334Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:26:31.355Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:26:31.355Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=25866
2026-12-15T02:26:31.355Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:26:31.359Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:31.359Z
2026-12-15T02:26:31.369Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:31.369Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: address=/tmp/plugin627682478 network=unix timestamp=2026-12-15T02:26:31.369Z
2026-12-15T02:26:31.386Z [DEBUG] refresh: tls_private_key.devops_rsa: no state, so not refreshing
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Marking Computed attributes with null configuration values as unknown (known after apply) in the plan to prevent potential Terraform errors: tf_resource_type=tls_private_key tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 @module=sdk.framework tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:250 timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 tf_resource_type=tls_private_key tf_attribute_path="AttributeName(\"private_key_openssh\")" @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 @module=sdk.framework tf_attribute_path="AttributeName(\"private_key_pem_pkcs8\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key tf_rpc=PlanResourceChange timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_attribute_path="AttributeName(\"private_key_pem\")" tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 tf_rpc=PlanResourceChange timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key tf_rpc=PlanResourceChange tf_attribute_path="AttributeName(\"public_key_fingerprint_md5\")" tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_pem\")" tf_resource_type=tls_private_key tf_rpc=PlanResourceChange timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_provider_addr=registry.terraform.io/hashicorp/tls @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_fingerprint_sha256\")" tf_resource_type=tls_private_key timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"id\")" tf_resource_type=tls_private_key tf_rpc=PlanResourceChange tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_rpc=PlanResourceChange tf_provider_addr=registry.terraform.io/hashicorp/tls @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_openssh\")" tf_req_id=cee42e8f-be8e-d06f-b15a-ef32863bd2a8 tf_resource_type=tls_private_key @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:31.388Z
2026-12-15T02:26:31.388Z [DEBUG] Resource instance state not found for node "local_file.private_key_pem", instance local_file.private_key_pem
2026-12-15T02:26:31.388Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: []
2026-12-15T02:26:31.388Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:31.390Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=25833
2026-12-15T02:26:31.390Z [DEBUG] provider: plugin exited
2026-12-15T02:26:31.390Z [DEBUG] refresh: local_file.private_key_pem: no state, so not refreshing
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Marking Computed attributes with null configuration values as unknown (known after apply) in the plan to prevent potential Terraform errors: tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a @module=sdk.framework tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:250 timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_attribute_path="AttributeName(\"content_base64sha256\")" tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a tf_provider_addr=registry.terraform.io/hashicorp/local timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"content_sha512\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a tf_rpc=PlanResourceChange @module=sdk.framework tf_resource_type=local_file @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_attribute_path="AttributeName(\"content_base64sha512\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a tf_rpc=PlanResourceChange timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file tf_rpc=PlanResourceChange @module=sdk.framework tf_attribute_path="AttributeName(\"content_md5\")" tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_attribute_path="AttributeName(\"id\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_attribute_path="AttributeName(\"content_sha256\")" tf_rpc=PlanResourceChange @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a tf_resource_type=local_file timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.392Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_req_id=b471dced-b1db-1ffd-5c62-6c0f3d24968a tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_attribute_path="AttributeName(\"content_sha1\")" tf_resource_type=local_file timestamp=2026-12-15T02:26:31.392Z
2026-12-15T02:26:31.393Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:31.394Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=25866
2026-12-15T02:26:31.394Z [DEBUG] provider: plugin exited
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Configuring Terraform AWS Provider: tf_mux_provider="*schema.GRPCProviderServer" @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:144 @module=aws tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a tf_rpc=ConfigureProvider timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Resolving credentials provider: tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving credentials: tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: Retrieved credentials: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:39 @module=aws.aws-base tf_aws.credentials_source="SharedConfigCredentials: /home/bob/.aws/credentials" tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a tf_rpc=ConfigureProvider timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: @module=aws.aws-base tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a tf_rpc=ConfigureProvider timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Creating AWS SDK v1 session: tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:168 @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a tf_rpc=ConfigureProvider timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.160Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving AWS account details: @module=aws tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=a00a9270-5369-cda7-c364-cc1bcda6b62a tf_rpc=ConfigureProvider @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:183 tf_mux_provider="*schema.GRPCProviderServer" timestamp=2026-12-15T02:26:33.160Z
2026-12-15T02:26:33.165Z [DEBUG] Resource instance state not found for node "aws_key_pair.devops_key_pair", instance aws_key_pair.devops_key_pair
2026-12-15T02:26:33.165Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: []
2026-12-15T02:26:33.165Z [DEBUG] refresh: aws_key_pair.devops_key_pair: no state, so not refreshing
2026-12-15T02:26:33.173Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:33.185Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=25846
2026-12-15T02:26:33.185Z [DEBUG] provider: plugin exited
2026-12-15T02:26:33.185Z [DEBUG] building apply graph to check for errors
2026-12-15T02:26:33.185Z [DEBUG] Resource state not found for node "tls_private_key.devops_rsa", instance tls_private_key.devops_rsa
2026-12-15T02:26:33.185Z [DEBUG] Resource state not found for node "local_file.private_key_pem", instance local_file.private_key_pem
2026-12-15T02:26:33.185Z [DEBUG] Resource state not found for node "aws_key_pair.devops_key_pair", instance aws_key_pair.devops_key_pair
2026-12-15T02:26:33.186Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem
2026-12-15T02:26:33.186Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa (expand)
2026-12-15T02:26:33.186Z [DEBUG] ProviderTransformer: "local_file.private_key_pem (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:26:33.186Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:26:33.186Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:26:33.186Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:26:33.186Z [DEBUG] ProviderTransformer: "local_file.private_key_pem" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:26:33.186Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair (expand)" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem (expand)" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa (expand)" references: []
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: [tls_private_key.devops_rsa (expand) tls_private_key.devops_rsa tls_private_key.devops_rsa]
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:26:33.186Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_key_pair.devops_key_pair will be created
  + resource "aws_key_pair" "devops_key_pair" {
      + arn             = (known after apply)
      + fingerprint     = (known after apply)
      + id              = (known after apply)
      + key_name        = "devops-kp"
      + key_name_prefix = (known after apply)
      + key_pair_id     = (known after apply)
      + key_type        = (known after apply)
      + public_key      = (known after apply)
      + tags_all        = (known after apply)
    }

  # local_file.private_key_pem will be created
  + resource "local_file" "private_key_pem" {
      + content              = (sensitive value)
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0400"
      + filename             = "/home/bob/devops-kp.pem"
      + id                   = (known after apply)
    }

  # tls_private_key.devops_rsa will be created
  + resource "tls_private_key" "devops_rsa" {
      + algorithm                     = "RSA"
      + ecdsa_curve                   = "P224"
      + id                            = (known after apply)
      + private_key_openssh           = (sensitive value)
      + private_key_pem               = (sensitive value)
      + private_key_pem_pkcs8         = (sensitive value)
      + public_key_fingerprint_md5    = (known after apply)
      + public_key_fingerprint_sha256 = (known after apply)
      + public_key_openssh            = (known after apply)
      + public_key_pem                = (known after apply)
      + rsa_bits                      = 4096
    }

Plan: 3 to add, 0 to change, 0 to destroy.
2026-12-15T02:26:33.293Z [DEBUG] command: asking for input: "\nDo you want to perform these actions?"

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

2026-12-15T02:26:35.662Z [INFO]  backend/local: apply calling Apply
2026-12-15T02:26:35.662Z [DEBUG] Building and walking apply graph for NormalMode plan
2026-12-15T02:26:35.662Z [DEBUG] Resource state not found for node "aws_key_pair.devops_key_pair", instance aws_key_pair.devops_key_pair
2026-12-15T02:26:35.662Z [DEBUG] Resource state not found for node "tls_private_key.devops_rsa", instance tls_private_key.devops_rsa
2026-12-15T02:26:35.662Z [DEBUG] Resource state not found for node "local_file.private_key_pem", instance local_file.private_key_pem
2026-12-15T02:26:35.662Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/tls"], implied first by tls_private_key.devops_rsa (expand)
2026-12-15T02:26:35.662Z [DEBUG] adding implicit provider configuration provider["registry.terraform.io/hashicorp/local"], implied first by local_file.private_key_pem (expand)
2026-12-15T02:26:35.662Z [DEBUG] ProviderTransformer: "local_file.private_key_pem (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:26:35.662Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:26:35.662Z [DEBUG] ProviderTransformer: "local_file.private_key_pem" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/local"]
2026-12-15T02:26:35.662Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair" (*terraform.NodeApplyableResourceInstance) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:26:35.662Z [DEBUG] ProviderTransformer: "tls_private_key.devops_rsa (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/tls"]
2026-12-15T02:26:35.662Z [DEBUG] ProviderTransformer: "aws_key_pair.devops_key_pair (expand)" (*terraform.nodeExpandApplyableResource) needs provider["registry.terraform.io/hashicorp/aws"]
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem" references: [tls_private_key.devops_rsa tls_private_key.devops_rsa tls_private_key.devops_rsa (expand)]
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "local_file.private_key_pem (expand)" references: [tls_private_key.devops_rsa tls_private_key.devops_rsa tls_private_key.devops_rsa (expand)]
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa" references: []
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair" references: [tls_private_key.devops_rsa tls_private_key.devops_rsa tls_private_key.devops_rsa (expand)]
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/aws\"]" references: []
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/tls\"]" references: []
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "provider[\"registry.terraform.io/hashicorp/local\"]" references: []
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "tls_private_key.devops_rsa (expand)" references: []
2026-12-15T02:26:35.663Z [DEBUG] ReferenceTransformer: "aws_key_pair.devops_key_pair (expand)" references: [tls_private_key.devops_rsa tls_private_key.devops_rsa tls_private_key.devops_rsa (expand)]
2026-12-15T02:26:35.663Z [DEBUG] Starting graph walk: walkApply
2026-12-15T02:26:35.664Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:35.664Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:35.667Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5"]
2026-12-15T02:26:35.667Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 pid=25971
2026-12-15T02:26:35.668Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5
2026-12-15T02:26:35.672Z [INFO]  provider.terraform-provider-tls_v4.4.2_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:35.672Z
2026-12-15T02:26:35.683Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:35.683Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: plugin address: network=unix address=/tmp/plugin3212542872 timestamp=2026-12-15T02:26:35.683Z
2026-12-15T02:26:35.691Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:35.691Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:35.695Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5"]
2026-12-15T02:26:35.695Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 pid=25999
2026-12-15T02:26:35.695Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5
2026-12-15T02:26:35.699Z [INFO]  provider.terraform-provider-local_v2.9.1_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:35.699Z
2026-12-15T02:26:35.708Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:35.708Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: plugin address: network=unix address=/tmp/plugin993445845 timestamp=2026-12-15T02:26:35.708Z
2026-12-15T02:26:35.715Z [DEBUG] created provider logger: level=debug
2026-12-15T02:26:35.715Z [INFO]  provider: configuring client automatic mTLS
2026-12-15T02:26:35.716Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Configuring provider: @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/provider.go:109 @module=tls tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=d5937a5a-a102-e1b5-fb95-486d2946cf80 tf_rpc=Configure timestamp=2026-12-15T02:26:35.716Z
2026-12-15T02:26:35.716Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: No proxy configuration detected: using provider defaults: @module=tls tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=d5937a5a-a102-e1b5-fb95-486d2946cf80 tf_rpc=Configure @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/provider.go:126 timestamp=2026-12-15T02:26:35.716Z
2026-12-15T02:26:35.720Z [DEBUG] provider: starting plugin: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 args=[".terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5"]
2026-12-15T02:26:35.720Z [DEBUG] provider: plugin started: path=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 pid=26009
2026-12-15T02:26:35.720Z [DEBUG] provider: waiting for RPC address: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5
2026-12-15T02:26:35.778Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Starting github.com/hashicorp/terraform-provider-aws@5.91.0 (go1.23.7)...
2026-12-15T02:26:35.778Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Initializing Terraform AWS Provider...
2026-12-15T02:26:35.803Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: configuring server automatic mTLS: timestamp=2026-12-15T02:26:35.803Z
2026-12-15T02:26:35.814Z [DEBUG] provider: using plugin: version=5
2026-12-15T02:26:35.814Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: plugin address: address=/tmp/plugin1479977297 network=unix timestamp=2026-12-15T02:26:35.814Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Marking Computed attributes with null configuration values as unknown (known after apply) in the plan to prevent potential Terraform errors: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_rpc=PlanResourceChange @module=sdk.framework tf_resource_type=tls_private_key @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:250 timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_provider_addr=registry.terraform.io/hashicorp/tls @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_resource_type=tls_private_key tf_rpc=PlanResourceChange tf_attribute_path="AttributeName(\"public_key_fingerprint_md5\")" tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_resource_type=tls_private_key tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_fingerprint_sha256\")" tf_provider_addr=registry.terraform.io/hashicorp/tls timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_resource_type=tls_private_key tf_attribute_path="AttributeName(\"public_key_pem\")" timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 @module=sdk.framework tf_attribute_path="AttributeName(\"private_key_pem\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key tf_rpc=PlanResourceChange timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_rpc=PlanResourceChange @module=sdk.framework tf_attribute_path="AttributeName(\"private_key_pem_pkcs8\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_resource_type=tls_private_key timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_resource_type=tls_private_key tf_rpc=PlanResourceChange @module=sdk.framework tf_attribute_path="AttributeName(\"public_key_openssh\")" @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_provider_addr=registry.terraform.io/hashicorp/tls timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_rpc=PlanResourceChange tf_attribute_path="AttributeName(\"id\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key timestamp=2026-12-15T02:26:35.824Z
2026-12-15T02:26:35.824Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: marking computed attribute that is null in the config as unknown: tf_resource_type=tls_private_key @module=sdk.framework tf_attribute_path="AttributeName(\"private_key_openssh\")" tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=78c01fd8-8d03-644b-1cfe-d0a237dc7e47 tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:35.824Z
tls_private_key.devops_rsa: Creating...
2026-12-15T02:26:35.824Z [INFO]  Starting apply for tls_private_key.devops_rsa
2026-12-15T02:26:35.824Z [DEBUG] tls_private_key.devops_rsa: applying the planned Create change
2026-12-15T02:26:35.825Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Creating private key resource: @module=tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_resource_type=tls_private_key tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:161 tf_provider_addr=registry.terraform.io/hashicorp/tls timestamp=2026-12-15T02:26:35.825Z
2026-12-15T02:26:35.825Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Loaded private key configuration: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_rpc=ApplyResourceChange @module=tls privateKeyConfig="{Algorithm:\"RSA\" RSABits:4096 ECDSACurve:\"P224\" PrivateKeyPem:<unknown> PrivateKeyOpenSSH:<unknown> PrivateKeyPKCS8:<unknown> PublicKeyPem:<unknown> PublicKeyOpenSSH:<unknown> PublicKeyFingerprintMD5:<unknown> PublicKeyFingerprintSHA256:<unknown> ID:<unknown>}" tf_resource_type=tls_private_key @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:169 timestamp=2026-12-15T02:26:35.825Z
2026-12-15T02:26:35.825Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Generating private key for algorithm: tf_resource_type=tls_private_key tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:184 @module=tls tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 algorithm=RSA timestamp=2026-12-15T02:26:35.825Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Marshalling private key to PEM: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:194 @module=tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_resource_type=tls_private_key timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Marshalling private key to PKCS#8 PEM: @module=tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_resource_type=tls_private_key @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:230 tf_provider_addr=registry.terraform.io/hashicorp/tls tf_rpc=ApplyResourceChange timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Marshalling private key to OpenSSH PEM (if supported): tf_resource_type=tls_private_key tf_provider_addr=registry.terraform.io/hashicorp/tls @module=tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:241 timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Storing private key info into the state: @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:254 tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key @module=tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_rpc=ApplyResourceChange timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Storing private key's public key info into the state: tf_provider_addr=registry.terraform.io/hashicorp/tls tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_rpc=ApplyResourceChange @module=tls tf_resource_type=tls_private_key @caller=github.com/hashicorp/terraform-provider-tls/internal/provider/resource_private_key.go:261 timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Value switched to prior value due to semantic equality logic: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 tf_provider_addr=registry.terraform.io/hashicorp/tls @module=sdk.framework tf_attribute_path=rsa_bits tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_resource_type=tls_private_key tf_rpc=ApplyResourceChange timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Value switched to prior value due to semantic equality logic: tf_attribute_path=ecdsa_curve tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/tls tf_resource_type=tls_private_key tf_rpc=ApplyResourceChange timestamp=2026-12-15T02:26:37.496Z
2026-12-15T02:26:37.496Z [DEBUG] provider.terraform-provider-tls_v4.4.2_x5: Value switched to prior value due to semantic equality logic: tf_req_id=886c5022-aef1-4d54-ca86-5840d10e3341 tf_resource_type=tls_private_key tf_attribute_path=algorithm tf_provider_addr=registry.terraform.io/hashicorp/tls tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 @module=sdk.framework timestamp=2026-12-15T02:26:37.496Z
tls_private_key.devops_rsa: Creation complete after 1s [id=67aba4ecaff6ed63cfbda697759546f6357aa79a]
2026-12-15T02:26:37.497Z [DEBUG] State storage *statemgr.Filesystem declined to persist a state snapshot
2026-12-15T02:26:37.498Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:37.499Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/tls/4.4.2/linux_amd64/terraform-provider-tls_v4.4.2_x5 id=25971
2026-12-15T02:26:37.499Z [DEBUG] provider: plugin exited
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Marking Computed attributes with null configuration values as unknown (known after apply) in the plan to prevent potential Terraform errors: @module=sdk.framework tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:250 tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 tf_resource_type=local_file timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_attribute_path="AttributeName(\"content_sha256\")" tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file tf_rpc=PlanResourceChange tf_attribute_path="AttributeName(\"content_base64sha256\")" tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_attribute_path="AttributeName(\"content_base64sha512\")" tf_resource_type=local_file tf_rpc=PlanResourceChange @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_attribute_path="AttributeName(\"id\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: @module=sdk.framework tf_attribute_path="AttributeName(\"content_md5\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_resource_type=local_file tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 tf_provider_addr=registry.terraform.io/hashicorp/local @module=sdk.framework tf_attribute_path="AttributeName(\"content_sha1\")" tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 timestamp=2026-12-15T02:26:37.501Z
2026-12-15T02:26:37.501Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: marking computed attribute that is null in the config as unknown: tf_req_id=3c8f4293-2b35-bf1c-6b8f-5a0bed466417 tf_resource_type=local_file tf_attribute_path="AttributeName(\"content_sha512\")" tf_provider_addr=registry.terraform.io/hashicorp/local tf_rpc=PlanResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwserver/server_planresourcechange.go:538 @module=sdk.framework timestamp=2026-12-15T02:26:37.501Z
local_file.private_key_pem: Creating...
2026-12-15T02:26:37.502Z [INFO]  Starting apply for local_file.private_key_pem
2026-12-15T02:26:37.502Z [DEBUG] local_file.private_key_pem: applying the planned Create change
2026-12-15T02:26:37.503Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Value switched to prior value due to semantic equality logic: tf_req_id=2608fcb7-6a17-2e34-ecf0-516c12953def tf_resource_type=local_file @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_attribute_path=directory_permission tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 timestamp=2026-12-15T02:26:37.503Z
2026-12-15T02:26:37.503Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Value switched to prior value due to semantic equality logic: @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 tf_rpc=ApplyResourceChange tf_resource_type=local_file @module=sdk.framework tf_attribute_path=content tf_provider_addr=registry.terraform.io/hashicorp/local tf_req_id=2608fcb7-6a17-2e34-ecf0-516c12953def timestamp=2026-12-15T02:26:37.503Z
2026-12-15T02:26:37.503Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Value switched to prior value due to semantic equality logic: tf_attribute_path=file_permission tf_req_id=2608fcb7-6a17-2e34-ecf0-516c12953def tf_resource_type=local_file tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local timestamp=2026-12-15T02:26:37.503Z
2026-12-15T02:26:37.503Z [DEBUG] provider.terraform-provider-local_v2.9.1_x5: Value switched to prior value due to semantic equality logic: tf_attribute_path=filename tf_req_id=2608fcb7-6a17-2e34-ecf0-516c12953def @caller=github.com/hashicorp/terraform-plugin-framework@v1.19.0/internal/fwschemadata/value_semantic_equality.go:91 @module=sdk.framework tf_provider_addr=registry.terraform.io/hashicorp/local tf_resource_type=local_file tf_rpc=ApplyResourceChange timestamp=2026-12-15T02:26:37.503Z
local_file.private_key_pem: Creation complete after 0s [id=d26e06ec5c0b0b7d2b3992ac012f0cf1f97bab36]
2026-12-15T02:26:37.504Z [DEBUG] State storage *statemgr.Filesystem declined to persist a state snapshot
2026-12-15T02:26:37.505Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:37.507Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/local/2.9.1/linux_amd64/terraform-provider-local_v2.9.1_x5 id=25999
2026-12-15T02:26:37.507Z [DEBUG] provider: plugin exited
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Configuring Terraform AWS Provider: tf_mux_provider="*schema.GRPCProviderServer" tf_rpc=ConfigureProvider @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:144 @module=aws tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 timestamp=2026-12-15T02:26:38.254Z
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Resolving credentials provider: tf_mux_provider="*schema.GRPCProviderServer" tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 @module=aws.aws-base tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_provider_addr=registry.terraform.io/hashicorp/aws timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 @module=aws.aws-base tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving credentials: @module=aws.aws-base tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 tf_mux_provider="*schema.GRPCProviderServer" timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.255Z [INFO]  provider.terraform-provider-aws_v5.91.0_x5: Retrieved credentials: tf_aws.credentials_source="SharedConfigCredentials: /home/bob/.aws/credentials" tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 @module=aws.aws-base tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:39 timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Loading configuration: tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 tf_rpc=ConfigureProvider @module=aws.aws-base @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:47 timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Creating AWS SDK v1 session: @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws tf_rpc=ConfigureProvider @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:168 tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.255Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: Retrieving AWS account details: @caller=github.com/hashicorp/terraform-provider-aws/internal/conns/config.go:183 tf_req_id=268c8e7d-750e-dd8b-f657-7920904b50b9 tf_rpc=ConfigureProvider @module=aws tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws timestamp=2026-12-15T02:26:38.255Z
2026-12-15T02:26:38.268Z [WARN]  Provider "registry.terraform.io/hashicorp/aws" produced an invalid plan for aws_key_pair.devops_key_pair, but we are tolerating it because it is using the legacy plugin SDK.
    The following problems may be the cause of any confusing errors from downstream operations:
      - .public_key: planned value cty.StringVal("ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDkBE/oeLoBrD83URAazYLI9xQYNZuiBHMArYK6kpotSEU0WX1VHOA8mykqiGs0ftebZwyao2jOMbsUOnKP3sT+sm1KgCn6PtzSWzvn7XsVG82oOSAy/piw1hgRzU93thDnDVXRgSvCZI3F3lno1eFTeRX6tIUtWVZiKk3hr+4wXu5ByTq70UUktBCA9Btpn4I4cGdJkSOjoKyp2cEhTBXnuRlQ1L3IqqO1PnnFXDBLzrcKZdKz4pFxprDLmp+9KocUjpWZeoaWE8LCFrdL//Nj4xmeSTU+M1QTzcu5CSbAyzPSP76y6ZVMPYEV4ROboWX/Ltp69u0GKt7eoqpGY3iU+0yc0sWW6EeW1/O1ycSgS8qGcJBV5TG5YWTMBKDUYtTBos5HzwKuHGbeZjBVZt8PKbAoBug+KhEh4yorNdzplZIwOwspPuWrGRxpZfQIH+VxHOQGoizxs/dgJs4vtNxCMF9xfGhZXE7JuSP+btOMzyqqZLY4YP0Mfp3YrKYAuV8UXqSqZYZ43uK3jFAA/o1C2qL6lcoBK+7XjDgtaRmZ0ELpiuSKt/tAzNQsn/zQcBJ9gqeVYmT2NpwsTC4xcgD/7ZFhgsA3gcEi/FOu1FNOVCFyu9J8SBNd2YN4BcbG0zgcZpTbqOlbNn5ssUWtw/KSbC/lmYVwrA7g2NkArie7Aw==") does not match config value cty.StringVal("ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDkBE/oeLoBrD83URAazYLI9xQYNZuiBHMArYK6kpotSEU0WX1VHOA8mykqiGs0ftebZwyao2jOMbsUOnKP3sT+sm1KgCn6PtzSWzvn7XsVG82oOSAy/piw1hgRzU93thDnDVXRgSvCZI3F3lno1eFTeRX6tIUtWVZiKk3hr+4wXu5ByTq70UUktBCA9Btpn4I4cGdJkSOjoKyp2cEhTBXnuRlQ1L3IqqO1PnnFXDBLzrcKZdKz4pFxprDLmp+9KocUjpWZeoaWE8LCFrdL//Nj4xmeSTU+M1QTzcu5CSbAyzPSP76y6ZVMPYEV4ROboWX/Ltp69u0GKt7eoqpGY3iU+0yc0sWW6EeW1/O1ycSgS8qGcJBV5TG5YWTMBKDUYtTBos5HzwKuHGbeZjBVZt8PKbAoBug+KhEh4yorNdzplZIwOwspPuWrGRxpZfQIH+VxHOQGoizxs/dgJs4vtNxCMF9xfGhZXE7JuSP+btOMzyqqZLY4YP0Mfp3YrKYAuV8UXqSqZYZ43uK3jFAA/o1C2qL6lcoBK+7XjDgtaRmZ0ELpiuSKt/tAzNQsn/zQcBJ9gqeVYmT2NpwsTC4xcgD/7ZFhgsA3gcEi/FOu1FNOVCFyu9J8SBNd2YN4BcbG0zgcZpTbqOlbNn5ssUWtw/KSbC/lmYVwrA7g2NkArie7Aw==\n")
aws_key_pair.devops_key_pair: Creating...
2026-12-15T02:26:38.268Z [INFO]  Starting apply for aws_key_pair.devops_key_pair
2026-12-15T02:26:38.268Z [DEBUG] aws_key_pair.devops_key_pair: applying the planned Create change
2026-12-15T02:26:38.268Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: [DEBUG] setting computed for "tags_all" from ComputedKeys
2026-12-15T02:26:38.269Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" tf_aws.sdk=aws-sdk-go-v2 tf_rpc=ApplyResourceChange rpc.service=EC2 aws.region=us-east-1 rpc.method=ImportKeyPair tf_mux_provider="*schema.GRPCProviderServer" tf_provider_addr=registry.terraform.io/hashicorp/aws @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 @module=aws tf_req_id=062f0a12-455e-3547-2a8f-a60594d3f12c tf_resource_type=aws_key_pair rpc.system=aws-api timestamp=2026-12-15T02:26:38.269Z
2026-12-15T02:26:38.269Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: aws.region=us-east-1 http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261215/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" rpc.system=aws-api tf_aws.sdk=aws-sdk-go-v2 @module=aws http.request.header.amz_sdk_request="attempt=1; max=25" http.url=http://aws:4566/ net.peer.port=4566 http.request.header.x_amz_date=20261215T022638Z http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/n" tf_mux_provider="*schema.GRPCProviderServer"
  http.request.body=
  | Action=ImportKeyPair&KeyName=devops-kp&PublicKeyMaterial=c3NoLXJzYSBBQUFBQjNOemFDMXljMkVBQUFBREFRQUJBQUFDQVFEa0JFL29lTG9CckQ4M1VSQWF6WUxJOXhRWU5adWlCSE1BcllLNmtwb3RTRVUwV1gxVkhPQThteWtxaUdzMGZ0ZWJad3lhbzJqT01ic1VPbktQM3NUK3NtMUtnQ242UHR6U1d6dm43WHNWRzgyb09TQXkvcGl3MWhnUnpVOTN0aERuRFZYUmdTdkNaSTNGM2xubzFlRlRlUlg2dElVdFdWWmlLazNocis0d1h1NUJ5VHE3MFVVa3RCQ0E5QnRwbjRJNGNHZEprU09qb0t5cDJjRWhUQlhudVJsUTFMM0lxcU8xUG5uRlhEQkx6cmNLWmRLejRwRnhwckRMbXArOUtvY1VqcFdaZW9hV0U4TENGcmRMLy9OajR4bWVTVFUrTTFRVHpjdTVDU2JBeXpQU1A3Nnk2WlZNUFlFVjRST2JvV1gvTHRwNjl1MEdLdDdlb3FwR1kzaVUrMHljMHNXVzZFZVcxL08xeWNTZ1M4cUdjSkJWNVRHNVlXVE1CS0RVWXRUQm9zNUh6d0t1SEdiZVpqQlZadDhQS2JBb0J1ZytLaEVoNHlvck5kenBsWkl3T3dzcFB1V3JHUnhwWmZRSUgrVnhIT1FHb2l6eHMvZGdKczR2dE54Q01GOXhmR2haWEU3SnVTUCtidE9NenlxcVpMWTRZUDBNZnAzWXJLWUF1VjhVWHFTcVpZWjQzdUszakZBQS9vMUMycUw2bGNvQksrN1hqRGd0YVJtWjBFTHBpdVNLdC90QXpOUXNuL3pRY0JKOWdxZVZZbVQyTnB3c1RDNHhjZ0QvN1pGaGdzQTNnY0VpL0ZPdTFGTk9WQ0Z5dTlKOFNCTmQyWU40QmNiRzB6Z2NacFRicU9sYk5uNXNzVVd0dy9LU2JDL2xtWVZ3ckE3ZzJOa0FyaWU3QXc9PQo%3D&Version=2016-11-15
  | [truncated...]
   http.request.header.amz_sdk_invocation_id=873bd831-f185-4bfe-8c79-9ebd02996ac3 http.request.header.content_type=application/x-www-form-urlencoded http.request_content_length=1046 tf_resource_type=aws_key_pair http.method=POST net.peer.name=aws tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=062f0a12-455e-3547-2a8f-a60594d3f12c @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 rpc.method=ImportKeyPair rpc.service=EC2 tf_aws.signing_region="" tf_rpc=ApplyResourceChange timestamp=2026-12-15T02:26:38.269Z
2026-12-15T02:26:38.969Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: aws.region=us-east-1 http.response.header.date="Tue, 15 Dec 2026 02:26:38 GMT" tf_aws.sdk=aws-sdk-go-v2 tf_aws.signing_region="" http.response_content_length=345 http.status_code=200 rpc.method=ImportKeyPair rpc.service=EC2 rpc.system=aws-api tf_rpc=ApplyResourceChange http.duration=699 http.response.header.x_amzn_requestid=54df2e74-9b0e-436a-8555-49a5ffec8c62 @module=aws http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_localstack=true tf_mux_provider="*schema.GRPCProviderServer" tf_resource_type=aws_key_pair @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=062f0a12-455e-3547-2a8f-a60594d3f12c
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <ImportKeyPairResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><keyFingerprint>11:a1:6e:49:5c:90:ac:43:d7:74:7b:a1:3b:7e:99:1d</keyFingerprint><keyName>devops-kp</keyName><keyPairId>key-94e5c615afb3750d7</keyPairId><requestId>54df2e74-9b0e-436a-8555-49a5ffec8c62</requestId></ImportKeyPairResponse>
   http.response.header.content_type=text/xml timestamp=2026-12-15T02:26:38.969Z
2026-12-15T02:26:38.969Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: setting endpoint: tf_rpc=ApplyResourceChange @caller=github.com/hashicorp/terraform-provider-aws/internal/service/ec2/service_endpoint_resolver_gen.go:34 tf_req_id=062f0a12-455e-3547-2a8f-a60594d3f12c aws.region=us-east-1 tf_mux_provider="*schema.GRPCProviderServer" rpc.service=EC2 tf_aws.endpoint="map[Headers:<nil> Properties:map[] URI:map[ForceQuery:false Fragment: Host: OmitHost:false Opaque: Path: RawFragment: RawPath: RawQuery: Scheme: User:<nil>]]" tf_aws.sdk=aws-sdk-go-v2 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_resource_type=aws_key_pair @module=aws rpc.method=DescribeKeyPairs rpc.system=aws-api timestamp=2026-12-15T02:26:38.969Z
2026-12-15T02:26:38.970Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Request Sent: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 http.request.header.authorization="AWS4-HMAC-SHA256 Credential=foo/20261215/us-east-1/ec2/aws4_request, SignedHeaders=amz-sdk-invocation-id;amz-sdk-request;content-length;content-type;host;x-amz-date, Signature=*****" net.peer.port=4566 aws.region=us-east-1 http.request.header.content_type=application/x-www-form-urlencoded rpc.method=DescribeKeyPairs tf_aws.sdk=aws-sdk-go-v2 tf_provider_addr=registry.terraform.io/hashicorp/aws @module=aws tf_aws.signing_region="" http.request_content_length=62
  http.request.body=
  | Action=DescribeKeyPairs&KeyName.1=devops-kp&Version=2016-11-15
   http.url=http://aws:4566/ http.request.header.amz_sdk_request="attempt=1; max=25" http.request.header.x_amz_date=20261215T022638Z http.user_agent="APN/1.0 HashiCorp/1.0 Terraform/1.11.0 (+https://www.terraform.io) terraform-provider-aws/5.91.0 (+https://registry.terraform.io/providers/hashicorp/aws) aws-sdk-go-v2/1.36.3 ua/2.1 os/linux lang/go#1.23.7 md/GOOS#linux md/GOARCH#amd64 api/ec2#1.209.0 m/n" rpc.system=aws-api tf_rpc=ApplyResourceChange tf_mux_provider="*schema.GRPCProviderServer" http.method=POST http.request.header.amz_sdk_invocation_id=07b562c4-eeac-4da2-bdda-9475f76f8f3a net.peer.name=aws rpc.service=EC2 tf_req_id=062f0a12-455e-3547-2a8f-a60594d3f12c tf_resource_type=aws_key_pair timestamp=2026-12-15T02:26:38.969Z
2026-12-15T02:26:38.973Z [DEBUG] provider.terraform-provider-aws_v5.91.0_x5: HTTP Response Received: @caller=github.com/hashicorp/aws-sdk-go-base/v2@v2.0.0-beta.62/logging/tf_logger.go:45 @module=aws http.response.header.content_type=text/xml http.response_content_length=433 tf_resource_type=aws_key_pair http.duration=3 tf_provider_addr=registry.terraform.io/hashicorp/aws tf_req_id=062f0a12-455e-3547-2a8f-a60594d3f12c
  http.response.body=
  | <?xml version='1.0' encoding='utf-8'?>
  | <DescribeKeyPairsResponse xmlns="http://ec2.amazonaws.com/doc/2016-11-15"><keySet><item><keyPairId>key-94e5c615afb3750d7</keyPairId><createTime>2026-12-15T02:26:38.967000Z</createTime><keyName>devops-kp</keyName><keyFingerprint>11:a1:6e:49:5c:90:ac:43:d7:74:7b:a1:3b:7e:99:1d</keyFingerprint></item></keySet><requestId>8a23bc98-943d-40c8-b0fe-1a81a4e58d57</requestId></DescribeKeyPairsResponse>
   http.response.header.date="Tue, 15 Dec 2026 02:26:38 GMT" http.response.header.x_amzn_requestid=8a23bc98-943d-40c8-b0fe-1a81a4e58d57 tf_aws.sdk=aws-sdk-go-v2 tf_rpc=ApplyResourceChange rpc.method=DescribeKeyPairs rpc.service=EC2 aws.region=us-east-1 http.response.header.server=TwistedWeb/24.3.0 http.response.header.x_localstack=true http.status_code=200 rpc.system=aws-api tf_aws.signing_region="" tf_mux_provider="*schema.GRPCProviderServer" timestamp=2026-12-15T02:26:38.973Z
aws_key_pair.devops_key_pair: Creation complete after 1s [id=devops-kp]
2026-12-15T02:26:38.975Z [DEBUG] State storage *statemgr.Filesystem declined to persist a state snapshot
2026-12-15T02:26:38.975Z [DEBUG] provider.stdio: received EOF, stopping recv loop: err="rpc error: code = Unavailable desc = error reading from server: EOF"
2026-12-15T02:26:38.985Z [INFO]  provider: plugin process exited: plugin=.terraform/providers/registry.terraform.io/hashicorp/aws/5.91.0/linux_amd64/terraform-provider-aws_v5.91.0_x5 id=26009
2026-12-15T02:26:38.985Z [DEBUG] provider: plugin exited

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.


```

</details>

<br>

Apply without a saved plan first does everything that plan does, which the log shows as backend/local: starting Apply operation, the validation walk, and then apply calling Plan, and the same planned output appears. Then the prompt Do you want to perform these actions? is shown, and only the word yes is accepted. The log line command: asking for input is that prompt. After the answer, apply calling Apply and Building and walking apply graph for NormalMode plan appear, and the walk is walkApply.

The resources are created in dependency order. The tls_private_key.devops_rsa goes first, since nothing depends on it, and it prints Creating.... The log shows the tls provider executing ApplyResourceChange, creating the private key resource, and Generating private key for algorithm RSA. This step takes about 1.7 seconds, from 02:26:35.8 to 02:26:37.5, because generating a 4096-bit RSA key needs real computation. After that the provider marshals the key into the formats listed earlier, namely PEM, PKCS#8 PEM, and OpenSSH PEM, and stores everything in the state. The lines Value switched to prior value due to semantic equality logic are harmless. They mean that Terraform kept the user's original form of a value, such as the algorithm RSA, when the provider's returned value was equivalent. The result is Creation complete after 1s [id=67aba4ec...], where the id is the SHA-1 checksum of the resource, as the schema description stated.

Next, local_file.private_key_pem is created, which writes the file in under a second and reports an id equal to the SHA-1 of the content. Last comes aws_key_pair.devops_key_pair. Here the log is the most instructive, because the real API conversation is visible. First a warning appears.

```bash
[WARN] Provider "registry.terraform.io/hashicorp/aws" produced an invalid plan for aws_key_pair.devops_key_pair,
but we are tolerating it because it is using the legacy plugin SDK.
  - .public_key: planned value cty.StringVal("ssh-rsa AAAA...") does not match config value cty.StringVal("ssh-rsa AAAA...\n")
```

The difference is a trailing newline character at the end of the public key. The tls provider's public_key_openssh value ends with a newline, which its own documentation mentions, and the AWS provider trims it. Terraform tolerates the mismatch because the AWS provider uses the older plugin SDK, and the result is only a warning. The clean way to avoid it is to wrap the value in trimspace(), as shown below.

Then the HTTP request is logged.

```bash
HTTP Request Sent: rpc.service=EC2 rpc.method=ImportKeyPair http.url=http://aws:4566/ ...
Action=ImportKeyPair&KeyName=devops-kp&PublicKeyMaterial=<base64 of the public key>&Version=2016-11-15
```

This confirms that the Terraform resource calls the ImportKeyPair API with the public key, encoded in base64, and not CreateKeyPair. The request is signed with AWS Signature Version 4, shown as AWS4-HMAC-SHA256 Credential=foo/..., where foo is the dummy key of the lab. The response is HTTP status 200 with an XML body containing keyFingerprint, keyName, and keyPairId. Terraform then immediately reads the object back with a DescribeKeyPairs request for KeyName.1=devops-kp, which is the standard pattern of confirming what was created. The result is Creation complete after 1s [id=devops-kp], and for aws_key_pair the id is simply the key name. The finish line is Apply complete! Resources: 3 added, 0 changed, 0 destroyed. The repeated line State storage *statemgr.Filesystem declined to persist a state snapshot is a debug message about throttled intermediate state writes, and the final state is saved when the run completes.

<br>
<br>

**The State File**

After apply, a file named terraform.tfstate exists in the folder. The state is how Terraform remembers what it manages. Without it, Terraform would not know that the key pair already exists and would try to create it again. On every later plan, Terraform compares three things, the configuration, the state, and the real world, and decides what to do.

The file is JSON. At the top, version 4 is the state format version, terraform_version is the version that wrote it, and serial is a counter that goes up every time a new version of the state is written, here 4, and it lets Terraform detect which copy is newer. The lineage is a unique ID created along with the state, so that a state file from a different project is never mixed up with this one. The outputs object is empty because the code defines no outputs. The resources list then has one entry per resource, each with the mode managed, which means Terraform created it, as opposed to data for data sources that only read information. It then has the type, the name, the provider, and a list of instances. Each instance has a schema_version, an attributes object with every attribute value, a list called sensitive_attributes naming the attributes that Terraform hides in command output, a private field with provider-internal data, and a dependencies list, here showing that aws_key_pair and local_file depend on tls_private_key.devops_rsa.

The attributes show the results of the apply. For aws_key_pair, the id and key_name are devops-kp, key_pair_id starts with key-, the fingerprint is the value returned by the API, and the arn is shown as arn:aws:ec2:us-east-1::key-pair/devops-kp with an empty account part, because of the emulated environment. The key_type is empty, which the real service would fill. The local_file entry contains the full content and the five checksums, and the tls_private_key entry contains the algorithm, rsa_bits 4096, the three private key formats, the public key in OpenSSH and PEM formats, and the MD5 and SHA-256 fingerprints.

This leads to the most important security fact. The sensitive marking only hides values in the terminal output. The state file stores the private key in plain text, in three formats, and also inside the local_file content. Anyone who can read terraform.tfstate has the private key. The state file must therefore never be committed to Git, its permissions should be restricted with chmod 600, and in real projects the state belongs in an encrypted remote backend with access control, such as an S3 bucket with encryption and locking. It also follows that this documentation must not paste a real state file, and the output shown in these notes should be treated the same way even for a lab.

A useful set of commands reads the state without opening the file.

```bash
terraform state list
terraform state show aws_key_pair.devops_key_pair
terraform show
```

The first lists all resource addresses, the second prints one resource's attributes, and the third prints the whole state in readable form, with sensitive values hidden. On the second and later runs that change the state, Terraform also keeps the previous version in terraform.tfstate.backup.

<br>
<br>

**Verification**

The file must exist with the right permission and the right content.

```bash
ls -l /home/bob/devops-kp.pem
head -1 /home/bob/devops-kp.pem
```

The listing should show -r-------- and the first line should be -----BEGIN RSA PRIVATE KEY-----. The public key can be recomputed from the private file and compared with the registered one.

```bash
ssh-keygen -y -f /home/bob/devops-kp.pem
```

This prints the public key in the OpenSSH format, which should match the public_key value in the state, apart from the trailing comment. The key pair can be checked on the AWS side with the CLI, pointing at the same endpoint that the provider used.

```bash
aws ec2 describe-key-pairs --key-names devops-kp
```

A rerun of terraform plan should now print No changes. Your infrastructure matches the configuration, which proves that the state, the code, and the real objects agree.

<br>
<br>

**Common Problems and Their Causes**

A failure with Inconsistent dependency lock file means the lock file does not match the providers the code needs, and terraform init, or terraform init -upgrade, fixes it. The error Duplicate provider configuration means the provider block was written twice, and the fix is to remove the extra block and not to delete the given provider.tf. Skipping terraform init entirely produces errors that the provider plugin is not installed. Syntax mistakes, such as a missing quotation mark or brace, are caught by terraform validate before any plan. If a resource such as the key pair already exists in AWS with the same name, apply fails with a duplicate error from the service, and validate and plan cannot see that, because only the real service knows about existing objects.

<br>
<br>


**Extra Practical Points Worth Remembering**

The first point is to declare every provider and pin its version. The three providers should be listed in a required_providers block, and since provider.tf already declares aws, a second terraform block in main.tf may declare the other two, as long as no provider is declared twice.

```bash
terraform {
  required_providers {
    tls   = { source = "hashicorp/tls",   version = "~> 4.0" }
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}
```

Without pinned versions, a new machine could download newer major versions than the ones tested. The lock file protects an existing project, but declared constraints document the intent.

The second point is to trim the public key. The expression public_key = trimspace(tls_private_key.devops_rsa.public_key_openssh) removes the trailing newline and silences the warning about the invalid plan seen in the apply log.

The third point is that Terraform's imported key fingerprint will not match the one printed by ssh-keygen, which is normal. In real AWS, the fingerprint of an imported key is the MD5 hash of the public key in DER format, which can be computed with openssl rsa -in devops-kp.pem -pubout -outform DER | openssl md5 -c, while the tls provider's public_key_fingerprint_md5 uses the OpenSSH wire format, so the two values differ. In this lab, the value comes from the LocalStack emulation, so it does not need to match anything. Keys created by AWS itself, as on Day 01 with create-key-pair, use yet another fingerprint method, namely SHA-1 of the private key.

The fourth point is that generating the private key inside Terraform is convenient for a lab, but in real projects it is discouraged, because the secret lands in the state. The usual professional pattern is to generate the key outside, with ssh-keygen, and pass only the public key to Terraform, for example with file("~/.ssh/id_rsa.pub"), or with the aws_key_pair resource's public_key argument pointing to a variable.

The fifth point concerns drift. If the .pem file is deleted by hand, the next plan detects the missing file during the refresh step and proposes to create it again, and if the key pair is deleted in AWS, plan proposes to import it again. This is Terraform comparing state with the real world. The command terraform plan -refresh-only shows such drift without proposing other changes.

The sixth point is cleanup. The command terraform destroy removes everything in the state, in reverse dependency order, so the file is deleted, then the AWS key pair, then the key in the state. Resources can also be targeted individually, but that should be done sparingly. The command terraform fmt rewrites the files into the canonical style, and terraform apply -auto-approve skips the confirmation prompt, which is useful only in automation.

The seventh point is that the dependency graph can be inspected with terraform graph, which prints it in DOT format, and with Graphviz installed, terraform graph | dot -Tpng > graph.png draws it. Terraform runs independent operations at the same time, ten at once by default, and the -parallelism option changes that number. In this configuration, the two resources that depend on the tls key can run in parallel after the key exists.

The eighth point is to keep the debug logs safe. The level DEBUG prints complete HTTP request bodies, and for some providers these can contain secrets. A log should be sent to a file with TF_LOG_PATH and not pasted into chats or tickets without reading it first. When finished, run unset TF_LOG to return to normal output.

The ninth point is a note about the older version of these notes, which suggested running rm provider.tf after a duplicate provider error. In this lab the provider file carries the LocalStack endpoints, so the right action is to leave it and write only resources in main.tf. Likewise, an earlier example set rsa_bits in quotation marks, which works only because of automatic type conversion.

<br>
<br>


**Key Outcome**

At the end of this task, the key pair devops-kp exists in the simulated AWS account, its private key is saved at /home/bob/devops-kp.pem with read-only permission for the owner, and Terraform holds the record of all three resources in terraform.tfstate. Along the way, the workflow became clear. Init downloads and locks the providers, validate checks the code locally by starting the providers and walking a dependency graph, plan compares the code with the state and the real world and marks unknowable values as known after apply, and apply creates the resources in dependency order through real API calls and records the result in the state.
