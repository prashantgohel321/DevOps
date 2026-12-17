# Kubernetes Level 01 Day 01: Deploying a Pod Using a Declarative Manifest

This task creates one pod with a manifest file, but a lot sits behind it. These notes cover what a pod is, how several containers live inside one pod, what the kubeconfig file is and how to reach the same cluster from another machine, the complete syntax of YAML, and a line-by-line reading of the dry-run and apply logs, together with the output of get and describe.

<br>
<br>

**The Task**

Create a pod named `pod-httpd` from the image `httpd:latest`, with the tag written out as `httpd:latest`. The pod must carry the label `app=httpd_app`, and its container must be named `httpd-container`. The kubectl tool on the jump host is already configured to talk to the cluster, which is why the home directory of the user thor contains a hidden `.kube` folder with a `config` file.

<br>
<br>

**What a Pod Is**

A pod is the environment in which Kubernetes runs your application. Suppose a Java application has been packaged as a Docker image. In Kubernetes you do not ask the cluster to run that container directly. You create a pod, and Kubernetes runs the container inside it. The **pod is a wrapper around one or more containers**, and it is the smallest unit that Kubernetes creates, schedules, and manages. Kubernetes starts it, stops it, monitors its health, and replaces it when it fails.

The word pod comes from the pea pod. Inside one pea pod, several peas grow together, share the same shell, and travel together. In the same way, a Kubernetes pod holds one or more closely related containers that live together, share the same environment, and always stay together. All containers of a pod are placed on the same node, started together, and removed together.

If an online shopping application runs in one pod and more users arrive than that pod can serve, Kubernetes can run several identical pods of the same application, and the traffic is spread across them. Creating and keeping that number of pods is the job of a higher-level object called a Deployment, which comes in later lessons.

<br>
<br>

**Pod Versus Docker Container**

A **Docker container** is <mark><b>one running instance of an image</b></mark>. A **pod** is what <mark><b>Kubernetes builds around one or more containers to run and manage them</b></mark>. When you run an image with Docker, Docker creates a container and your Java application starts inside it. On Kubernetes, the same image is placed in a pod, and the container runs inside that pod. Docker's concern is running containers, and Kubernetes' basic unit of management is the pod.

The practical differences are these. A <mark><b>pod has its own IP address</b></mark>, and every container in the pod shares it, so the containers reach each other on localhost. Containers in a pod can share storage through volumes. A pod is the unit of scheduling, so you cannot place one container of a pod on node A and another on node B. And a pod is disposable. When a pod dies, a controller creates a new pod with a new IP address and a new name, and does not revive the old one.

<br>
<br>

**How Several Containers Live in One Pod**

When a pod is created, the scheduler chooses a node, and the kubelet on that node asks the container runtime to start the pod. The runtime first creates a small hidden container, often called the **pause container** or the **sandbox**, which owns the network namespace of the pod, and then starts every application container so that it joins that namespace. A **namespace** is <mark><b>a Linux feature that gives a process its own isolated view of something</b></mark>, such as the network. This is why all containers of one pod share one IP address and can talk over localhost. For storage, containers do not share files by default. Each container has its own filesystem from its image, and sharing happens only through a volume that is mounted into more than one container. Because they share one network space, two containers in the same pod cannot listen on the same port.

If the Java application listens on port 8080, another container in the same pod can reach it at `localhost:8080`, without any Service or pod IP. The pause container can be seen on the node with the runtime tool, for example sudo crictl pods and sudo crictl ps, where crictl is the command line client for container runtimes that follow the Kubernetes interface.

<br>
<br>


**Checking and Entering the Containers of a Pod**

The first command lists pods, and its READY column shows how many containers of each pod are running, so 2/2 means that both of two containers are ready.

```bash
kubectl get pods
kubectl describe pod mypod
kubectl get pod mypod -o jsonpath='{.spec.containers[*].name}'
```

The describe command shows the Containers section with every container, its image, state, and restart count. The jsonpath command prints only the container names, for example java-app logging-agent. A table of names and images is also possible.

```bash
kubectl get pod mypod -o jsonpath='{range .spec.containers[*]}{.name}{"\t"}{.image}{"\n"}{end}'
```

To open a shell in one specific container, use exec.

```bash
kubectl exec -it mypod -c java-app -- /bin/sh
```

Here exec runs a command inside a container, the option -i keeps the input open and -t gives a terminal, so -it together make the session interactive. The option -c names the container, which is required when the pod has more than one, and without it kubectl uses the first container and prints a notice. The double hyphen -- separates kubectl's own options from the command to run inside the container, so that options meant for the command are not read by kubectl. Many slim images contain only sh and not bash, so /bin/sh is the safer choice. Logs are read per container as well.

```bash
kubectl logs mypod -c java-app
kubectl logs mypod -c logging-agent
kubectl logs mypod --all-containers=true
kubectl logs -f mypod -c java-app
kubectl logs mypod -c java-app --previous
```

The option -f follows the log live, and --previous shows the log of the earlier instance of a container that has restarted, which is the key to debugging crash loops.

<br>
<br>

**Why Put More Than One Container in a Pod**

Containers are not put into one pod only because Kubernetes allows it. They share a pod when they must work together as one unit, sharing the same network and storage and living and dying together. A Java application that processes customer orders is the main container. A second container collects its log files and ships them to a central logging system. The logging container is useless without the application, it needs to read the files the application writes, and it must be on the same node, so both belong in one pod. This arrangement is called the sidecar pattern, like a sidecar attached to a motorcycle. Other common forms are a proxy container that handles network traffic before it reaches the application, which is how service meshes such as Istio inject Envoy, an adapter that converts the application's output into the format another system expects, and an ambassador that represents a remote service as localhost. Separately from these, an init container is a container that runs to completion before the application containers start, for example to wait for a database or to download configuration. In recent Kubernetes versions, such as the 1.34 shown in the logs, a sidecar can also be declared natively as an init container with restartPolicy: Always, so that it starts before the application and stays running beside it.

A Java application and a MySQL database should not share a pod, even though they cooperate. They have different jobs and scale independently. If the pod were scaled to five copies for more web traffic, there would be five databases with five separate sets of data, which breaks the application. So they go in separate pods that find each other through a Service. The rule is that containers that must work closely as one unit share a pod, and independent applications get their own pods.

Here is a runnable example of the sidecar idea, with a web server and a log reader sharing a volume.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-logger
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:1.27
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  - name: log-agent
    image: busybox:1.36
    command: ["sh", "-c", "tail -F /var/log/nginx/access.log"]
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  volumes:
  - name: logs
    emptyDir: {}
```

The volume named logs is an emptyDir, a scratch folder that lives as long as the pod, and it is mounted at the same path in both containers, so what nginx writes, the log agent reads. After applying it, kubectl get pods shows 2/2 under READY. The localhost sharing can be proven by calling the web container from the other one.

```bash
kubectl exec -it web-with-logger -c log-agent -- wget -qO- http://localhost:80
kubectl logs web-with-logger -c log-agent
```

The first command reaches nginx through localhost, even though the command runs in the busybox container, and the second shows the access line that the request produced.

<br>
<br>


**What the kubeconfig File Is**

The file /home/thor/.kube/config is the kubeconfig. It tells kubectl which cluster to talk to, which identity to use, and which combination of the two is currently active. Kubectl has no built-in knowledge of any cluster, so without this file every command fails with a message about connection refused on localhost:8080. The file is YAML with a fixed layout of several lists plus one setting.

The clusters list holds the clusters that kubectl can reach. Each entry has a name, here default, and a cluster block with two parts. The server is the address of the Kubernetes API server, here https://127.0.0.1:6443. The API server is the front door of the cluster, and everything, including every kubectl command, is an HTTPS request to it, and 6443 is its usual port. The value 127.0.0.1 means this very machine, which fits the logs where the node is called jump-host, so in this lab the control plane runs on the same machine as the shell. The certificate-authority-data is the base64-encoded certificate of the cluster's certificate authority. Kubectl uses it to check that the server really is the cluster's API server and not an impostor, as with the trusted certificate in the mirror notes.

The users list holds identities. The entry named default contains client-certificate-data and client-key-data, which are the base64-encoded client certificate and its private key. Together they act as a login. Kubernetes reads the username from the certificate's common name and the groups from its organization fields, and decoding the certificate here shows the identity system:admin in the group system:masters, which Kubernetes treats as full cluster administrator. Other login styles exist, such as a bearer token, a username and password, or an exec plugin that runs a command to fetch a short-lived token, which is how managed clouds such as EKS work.

The contexts list binds one cluster, one user, and optionally a default namespace under a name. The entry named default points to the cluster default and the user default. The setting current-context names the context that kubectl uses when no other is requested. The remaining fields, apiVersion: v1 and kind: Config, identify the file type.

The long text values are base64. Base64 is a way of writing binary or multi-line data as plain text, and it is not encryption. The certificate fields decode back into normal PEM text, and they can be inspected.

```bash
grep certificate-authority-data ~/.kube/config | awk '{print $2}' | base64 -d | openssl x509 -noout -subject -issuer -dates
grep client-certificate-data ~/.kube/config | awk '{print $2}' | base64 -d | openssl x509 -noout -subject -dates
```

The subject lines include names such as k3s-server-ca and k3s-client-ca, and the service range 10.43.0.0/16 seen in the get all output is the k3s default, so this lab cluster is almost certainly k3s, a lightweight Kubernetes distribution. The dates show that the certificates were issued on the day the lab started and are valid for a year or more, and the CA for ten years.

The file can be handled with kubectl itself.

```bash
kubectl config view                  # secrets are shown as DATA+OMITTED or REDACTED
kubectl config view --raw            # shows everything
kubectl config current-context
kubectl config get-contexts
kubectl config use-context default
kubectl config set-context --current --namespace=kube-system
```

Where kubectl looks for the file is decided in this order. The option --kubeconfig wins, then the environment variable KUBECONFIG, which may list several files separated by colons that are merged, and finally ~/.kube/config. The log line Config loaded from file: /home/thor/.kube/config confirms which one was used.

This file is a secret. Whoever holds it is cluster administrator. It must have permission 600, it must never be committed to Git or pasted into notes and chats, and a copy that has been exposed should be treated as compromised and its credentials rotated.

<br>
<br>


**Accessing the Same Cluster from Another Machine**

Install kubectl on the local machine, and then give it a kubeconfig that reaches the cluster. The simplest way is copying the file, for example with scp thor@<jump-host>:~/.kube/config ./lab-config, and then pointing kubectl at it with export KUBECONFIG=$PWD/lab-config. But it will not work unchanged, because of the server line. The address 127.0.0.1 means this machine, so on your laptop it refers to your laptop. Two correct solutions exist.

The first is to change the server to an address that the API server can actually be reached on, such as https://203.0.113.10:6443, where the port must be open in the firewall and security group between the two machines. A new problem then appears. The API server's certificate lists the names and addresses it is valid for, in its subject alternative names, and a typical default list contains 127.0.0.1, the in-cluster service address, and the node's own name, but not the new address. Kubectl then refuses with an error like x509: certificate is valid for 127.0.0.1, 10.43.0.1, not 203.0.113.10. The proper fix is to add the address to the certificate when the cluster is set up, with the option --tls-san in k3s or certSANs in the kubeadm configuration. The kubeconfig also accepts tls-server-name, which sets the name used for checking the certificate, and insecure-skip-tls-verify: true, which switches checking off and should never be used outside experiments.

The second solution is an SSH tunnel, which needs no change in the cluster.

```bash
ssh -N -L 16443:127.0.0.1:6443 thor@<jump-host-ip>
```

This forwards port 16443 on your laptop to port 6443 on the jump host, through the encrypted SSH connection. In the copied kubeconfig, set the server to https://127.0.0.1:16443. The certificate check still passes, because 127.0.0.1 is on the certificate. The tunnel must stay open while kubectl is used, and a different local port is chosen so that it does not clash with a local cluster.

A kubeconfig can also be built from scratch with commands, which is useful when only the pieces are available.

```bash
kubectl config set-cluster lab-cluster --server=https://203.0.113.10:6443 \
  --certificate-authority=ca.crt --embed-certs=true
kubectl config set-credentials lab-admin \
  --client-certificate=admin.crt --client-key=admin.key --embed-certs=true
kubectl config set-context lab --cluster=lab-cluster --user=lab-admin --namespace=default
kubectl config use-context lab
```

The option --embed-certs=true stores the certificate data inside the file, as base64, instead of pointing to separate files. Each command above fills one section of the file, namely clusters, users, and contexts, and use-context sets current-context. The files ca.crt, admin.crt, and admin.key can be obtained by base64-decoding the corresponding fields of the existing file, as in the commands shown earlier. After that, test the connection with the commands below.

```bash
kubectl cluster-info
kubectl get nodes
curl -k https://203.0.113.10:6443/version
```

If these fail, check in order that the port is reachable, for example with nc -zv 203.0.113.10 6443, that the certificate lists the address, and that the credentials are valid.

When several clusters are in use, each gets its own cluster, user, and context entry in one merged file, and kubectl config use-context switches between them. To merge files into one, use KUBECONFIG=a:b kubectl config view --flatten > merged. For daily use by a team, giving everyone the system:admin certificate is poor practice. Better is to create a separate user with limited rights through RBAC, role-based access control, and to hand out a kubeconfig for that user only.

<br>
<br>


**YAML Syntax in Full**

YAML is a human-friendly data format, and Kubernetes manifests are written in it. The name, according to the standard, is the recursive acronym YAML Ain't Markup Language. Files normally end in .yaml or .yml. Every YAML file is built from three kinds of things, scalars, mappings, and sequences, and a few rules about indentation and quoting.

Structure comes from indentation, and only spaces may be used. A tab character is not allowed and causes an error. The usual convention is two spaces per level, and what matters is that all siblings, the items at the same level, have exactly the same indentation. A child is indented more than its parent, and a wrong amount of indentation changes the meaning of the file or breaks it. Comments start with a hash character and run to the end of the line, and a hash inside a value must have a space before it to count as a comment. YAML is case sensitive, so Pod and pod differ.

A scalar is a single value. Text is a string, and it may be written without quotes, such as httpd, when it contains nothing special. Whole numbers and decimals such as 80 and 1.5 are numbers. The words true and false are booleans, and null, ~, or an empty value mean no value. A string may be written in single quotes, in which every character is literal and a single quote inside is written twice, as in 'it''s'. A string in double quotes understands escape sequences such as \n for a newline, \t for a tab, \" for a quote, and \u00e9 for a Unicode character. Quotes are required when plain text would be misread. That applies to a value containing a colon followed by a space, or a space followed by a hash, to a value starting with one of the characters [ ] { } , & * ! | > ' " % @ and the backtick, and to a value with leading or trailing spaces. It also applies when text looks like another type. The value "true", "123", or "null" quoted stays a string, while unquoted it becomes a boolean, a number, or nothing. Older YAML versions, still used by many tools, also read yes, no, on, and off as booleans, so a country code written as no becomes false, which is known as the Norway problem. A value like 1.10 becomes the number 1.1 and loses its zero, a value like 0644 can be read as an octal number, and 22:22 can be read as a time value in base 60. In Kubernetes this matters directly, because label values and environment variable values must be strings. Writing value: true under an environment variable fails with a message that a boolean cannot be converted into a string, and the fix is value: "true". The same applies to a label such as version: "1".

A mapping is a set of key and value pairs, written as a key, a colon, a space, and a value. The space after the colon is required. A value may itself be a mapping, written on the following lines with deeper indentation, which is how nesting works.

```yaml
metadata:
  name: pod-httpd
  labels:
    app: httpd_app
```

Here metadata maps to a mapping that has the keys name and labels, and labels maps to another mapping. Keys within one mapping must be unique, and a duplicated key is an error in strict validation, which kubectl enables. A key with nothing after the colon has the value null.

A sequence is an ordered list, with each item starting with a hyphen followed by a space, at the same indentation.

```yaml
args:
- "--port"
- "80"
```

Each item may be a scalar, a mapping, or another sequence. A list of mappings is written by putting the first key of each mapping on the hyphen line, and the remaining keys of that mapping aligned under it.

```yaml
containers:
- name: httpd-container
  image: httpd:latest
- name: sidecar
  image: busybox:1.36
```

The hyphen counts as part of the indentation, which is why image is aligned under name, two characters to the right of the hyphen. It is equally valid to indent the hyphen under the parent key, with the items two spaces further in.

Flow style is the compact form that looks like JSON, using square brackets for lists and curly braces for mappings. It is written as command: ["sh", "-c", "echo hello"] or labels: {app: web, tier: front}. Empty containers are written [] and {}, as in emptyDir: {}, which you will meet often in Kubernetes. In fact JSON is almost completely valid YAML, which is why Kubernetes can accept either, and why the object that kubectl actually sends in the logs below is the JSON form of the YAML file.

Long text is handled with block scalars. A pipe character starts a literal block that keeps the line breaks exactly, and a greater-than sign starts a folded block in which single line breaks become spaces, so that a long sentence can be wrapped in the file.

```yaml
script: |
  echo "line one"
  echo "line two"
description: >
  This is one long sentence
  written over two lines.
```

A minus after the indicator, as in |-, removes the final newline, and a plus, as in |+, keeps all trailing newlines. Block scalars are used for scripts and configuration files embedded in ConfigMaps.

One file may hold several documents separated by a line of three hyphens, and kubectl apply -f creates every object in the file in order. A line of three dots may end a document, though it is rarely used.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
---
apiVersion: v1
kind: Pod
metadata:
  name: p1
  namespace: demo
```

Anchors, aliases, and merge keys avoid repetition inside a file. An anchor is declared with an ampersand, an alias reuses it with an asterisk, and the merge key << copies a whole mapping.

```yaml
base: &base
  image: nginx:1.27
  imagePullPolicy: IfNotPresent
web:
  <<: *base
  name: web
```

This is a YAML feature that is resolved when the file is read, so Kubernetes only ever sees the expanded result, and it works in a single file only. Explicit types can be forced with tags such as !!str, as in !!str 123, which is rare. The file encoding should be UTF-8, with Unix line endings, and trailing spaces and invisible characters pasted from documents are a common cause of mysterious errors.

Several tools help to check a YAML file before using it. The command kubectl apply --dry-run=client -f file.yaml checks it against the Kubernetes schemas, yamllint file.yaml checks style and syntax in general, and Python can load it, as in python3 -c 'import yaml,sys; print(yaml.safe_load(open("pod.yaml")))', which prints the parsed structure, so that the nesting can be seen exactly. The command kubectl explain pod.spec.containers describes which fields exist, and it is the Kubernetes counterpart of the schema command used for Terraform.

**The Pod Manifest, Line by Line**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: pod-httpd
  labels:
    app: httpd_app

spec:
  containers:
  - name: httpd-container
    image: httpd:latest
```

Every Kubernetes object has the same four top-level parts. The apiVersion says which API group and version defines the object. For core objects such as Pod, Service, ConfigMap, and Namespace, the group is empty and the value is simply v1, while for others it takes the form group/version, for example apps/v1 for Deployments. The kind says which type of object is described. The metadata identifies it, and name is required and must be unique among objects of the same kind in the namespace. Labels are key and value pairs attached to the object, and they are how other objects find it. A label key and value may contain letters, digits, hyphens, underscores, and dots, must start and end with a letter or digit, and are at most 63 characters, so httpd_app is valid. The spec holds the desired state, and for a pod its main field is containers, which is a list, because a pod can hold several. Each container needs at least a name and an image. The name must be unique within the pod and is used by commands such as kubectl logs -c. The image has the form name:tag, here the official httpd image, which is the Apache web server, with the tag latest.

The same file in JSON form is the following, and it is exactly what the logs below show kubectl sending to the server.

```json
{"apiVersion":"v1","kind":"Pod","metadata":{"name":"pod-httpd","labels":{"app":"httpd_app"}},"spec":{"containers":[{"name":"httpd-container","image":"httpd:latest"}]}}
```

The namespace is absent from the file. A namespace is a named partition of the cluster, and objects without a namespace go into the one set by the current context, which is default here.

<br>
<br>


**Dry Run: What It Is**

```bash
kubectl apply --dry-run=client -f pod.yaml -v=8
```

A dry run asks kubectl to go through the steps of an operation without making the change. The option has three values. With none, the default, the change is made for real. With client, kubectl does the checking and preparation on your machine, and nothing is created, and it prints what would happen. With server, kubectl sends the request to the API server marked as a dry run, and the server processes it fully, including schema validation, defaulting, and admission checks such as quotas and policy webhooks, but does not save it. The server mode is therefore the more accurate test, and it can be combined with -o yaml to see the object as the cluster would store it, including all the defaults the server adds.

```bash
kubectl apply --dry-run=server -f pod.yaml -o yaml
kubectl diff -f pod.yaml
```

The second command, diff, shows what an apply would change on an existing object. The client mode in the lab did not even contact the server for validation of the object. It can only say that the manifest is well formed and that the object does not exist yet, so it cannot catch problems that only the server knows, such as a missing namespace or a quota.

The option -v=8 raises the verbosity of kubectl's own logging. The levels run from 0 to 10, where 6 shows the URLs of the requests, 7 adds the HTTP headers, 8 adds the contents of requests and responses, truncated, and 9 shows them untruncated. Level 8 therefore reveals the conversation between kubectl and the API server, which is why it is useful for learning.

<br>
<br>


**Reading the Dry-Run Log**

The first lines begin with I, for the information severity, followed by the date, a process number, the source file and line, and the message, in the style of the Kubernetes logging library. The line Config loaded from file: /home/thor/.kube/config shows that kubectl found the kubeconfig. The several lines Feature gate default state are about client library switches such as InOrderInformers and WatchListClient, which are experimental internal behaviors of the client library, shown with their defaults, and they are not relevant to the task.

Then comes the first real request.

```text
Request verb="GET" url="https://127.0.0.1:6443/openapi/v3?timeout=32s"
Response status="200 OK"
```

Kubectl asks the API server for the index of its OpenAPI schemas. OpenAPI is a standard description format for APIs, and the schema says exactly which fields every object type has and of what type. Kubectl needs it to check your YAML before sending it, so a misspelled field such as contaners is rejected locally with an error about an unknown field. The response body is a list of paths, such as api, api/v1, apis, and apis/admissionregistration.k8s.io, each with a link that contains a long hash. The hash identifies the exact content, so a link changes only when the schema changes, which makes caching safe. The request URL also has timeout=32s, the time that kubectl will wait. The response headers are worth knowing. Audit-Id is a unique identifier of this request in the cluster's audit log, useful to find it later. Cache-Control and Last-Modified are normal caching headers. Content-Length and Content-Type describe the body. Date is the server's clock. The two headers named X-Kubernetes-Pf-Flowschema-Uid and X-Kubernetes-Pf-Prioritylevel-Uid belong to API Priority and Fairness, the mechanism by which the API server classifies requests into flows and priority levels, so that one noisy client cannot starve the others, and they tell which flow schema and priority level handled this request. The final milliseconds=1 is the time of the request. The body in the log is cut at a fixed length with a note such as truncated 10995 chars, because at level 8 the contents are shortened.

The next request fetches one of those schemas.

```text
GET https://127.0.0.1:6443/openapi/v3/api/v1?hash=AAB28B...&timeout=32s
Response 200 OK  Content-Length: 1452085  Cache-Control: public, immutable  Expires: Fri, 17 Dec 2027 ...
```

This is the schema of the core API group version v1, where pods live. It is about 1.4 MB, which explains the large body, and the headers say public, immutable, and an expiry one year ahead, since the hash guarantees that it will not change. Kubectl therefore keeps a copy in its cache directory, ~/.kube/cache. In the real apply that follows, the same request returns the header X-From-Cache: 1 and the old Date from 04:08:19, which proves that the second run was served from the local cache, without downloading the schema again. It also explains why the directory listing after the dry run shows that .kube now has a subfolder and its modification time changed to 04:08.

Next come the discovery requests, GET /api and GET /apis, with an Accept header asking for apidiscovery.k8s.io, version v2. Discovery answers the question of what kinds of objects this cluster has. The response lists every API group, its versions, and its resources with their kind, whether they are namespaced or cluster-wide, the verbs they allow, such as create, get, list, delete, and watch, and their short names, for example cm for configmaps and ep for endpoints. Kubectl uses this to translate the kind Pod and the version v1 in your file into the resource pods in the core group, and to learn that pods belong to a namespace.

Then the decisive request appears.

```text
GET https://127.0.0.1:6443/api/v1/namespaces/default/pods/pod-httpd
Response status="404 Not Found"
{"kind":"Status","status":"Failure","message":"pods \"pod-httpd\" not found","reason":"NotFound","code":404}
```

The URL shows how the Kubernetes REST API is built, with /api/v1 for the core group, /namespaces/default for the namespace, then the resource pods, and the name pod-httpd. The namespace default came from the kubeconfig context, since the manifest named none. Apply means make the cluster match this file, so kubectl first looks up the live object. The answer 404 with the reason NotFound is not an error here. It simply means that the object does not exist, so the action is a create. If the pod existed, kubectl would compare three things, the file, the live object, and the last applied configuration stored in an annotation, and send only the changes as a patch.

In client mode the run ends here. The line pod/pod-httpd created (dry run) is printed by kubectl itself, and no create request was sent, which is why nothing exists in the cluster afterwards, and the final line Running apply post-processor function is internal clean-up. Note again that the 404 check is the only conversation with the cluster about the object, so everything else was checked locally, against the cached schema.

<br>
<br>


**Reading the Real Apply Log**

```bash
kubectl apply -f pod.yaml -v=8
```

The first part repeats the same steps, now with the schema served from the cache and the same GET with the 404 answer. Then the new part follows.

```text
POST https://127.0.0.1:6443/api/v1/namespaces/default/pods?fieldManager=kubectl-client-side-apply&fieldValidation=Strict
Response status="201 Created"
```

The verb POST creates an object. The URL points to the collection of pods in the namespace, because the server will assign the object's own address. Two query parameters matter. The fieldManager names the actor that makes the change, here kubectl-client-side-apply, and the server records in the object which manager set which fields, so that conflicts between different tools can be detected later. The fieldValidation=Strict asks the server to reject the request if it contains unknown or duplicate fields, instead of silently ignoring them.

The request body is logged, and it shows what kubectl really sent, which is more than the file.

```json
{"apiVersion":"v1","kind":"Pod",
 "metadata":{"annotations":{"kubectl.kubernetes.io/last-applied-configuration":"{...}"},
             "labels":{"app":"httpd_app"},"name":"pod-httpd","namespace":"default"},
 "spec":{"containers":[{"image":"httpd:latest","name":"httpd-container"}]}}
```

Kubectl converted the YAML into JSON, filled in the namespace default, and added an annotation named kubectl.kubernetes.io/last-applied-configuration, which holds a copy of the file's content as JSON. This copy is what the next apply uses as the reference when working out what you removed from the file, since a field that disappears from the file must be removed from the object, and only the stored copy tells kubectl that you once set it. An annotation is like a label for non-identifying information and may hold large text.

The response is 201 Created, with a body of 2,434 bytes, which is the pod as the server stored it. The server added several things. The metadata gained a uid, a unique identifier that never repeats, a resourceVersion, here 3791, which is a counter of the object's version in the datastore and is used to detect concurrent edits, a generation of 1, a creationTimestamp, and the managedFields list that records the field ownership by the manager. The spec was completed with defaults, and the managedFields in the log already name some of them, namely imagePullPolicy, resources, and terminationMessagePath. Others added by the server include dnsPolicy: ClusterFirst, restartPolicy: Always, terminationGracePeriodSeconds: 30, schedulerName: default-scheduler, and the default service account with its token volume. The default pull policy depends on the tag. For the tag latest, or for no tag, it is Always, so the image is checked and pulled at every container start, while for any other tag it is IfNotPresent. This is one reason why production manifests avoid latest. The status at this moment is Pending, and the scheduler and kubelet take over from here. The printed result is pod/pod-httpd created.

<br>
<br>


**Verifying and Reading the Output**

```bash
kubectl get all
```

This listed the pod pod-httpd, with READY 1/1, STATUS Running, RESTARTS 0, and AGE 6s, and also a service named kubernetes of type ClusterIP at 10.43.0.1 on port 443. That service is created by the cluster itself, and it is the in-cluster address of the API server, so the application pods can talk to the API server through it. A word of warning applies to the name of the command, because get all does not show everything. It lists only a fixed group of resource types, such as pods, services, deployments, replicasets, and jobs, and omits for example ConfigMaps, Secrets, Ingresses, and PersistentVolumeClaims.

```bash
kubectl get pods -o wide
```

The option -o wide adds columns. The IP column shows 10.22.0.9, which is the pod's own address from the cluster's pod network, and this address is not reachable from outside and changes when the pod is recreated. The NODE column shows jump-host, which confirms that this is a single-node cluster in which the jump host is also the worker. The columns NOMINATED NODE and READINESS GATES are normally empty. A nominated node is set when the scheduler reserves a node for a pod that is waiting for another pod to be evicted, and readiness gates are extra conditions that an external controller must set before the pod counts as ready.

```bash
kubectl describe pod pod-httpd
```

Each part of the output has a meaning. Name and Namespace identify the pod. Priority 0 is the scheduling priority, which is the default. Service Account default is the identity that processes in the pod use when they talk to the API server. Node shows the node name and its IP address. Start Time is when the kubelet accepted the pod. Labels shows app=httpd_app, which confirms the requirement. Annotations is none, because describe hides the long last-applied-configuration annotation. Status Running and the IP lines repeat the earlier facts.

In the Containers section, the entry httpd-container confirms the name from the task. The Container ID begins with containerd://, which says that the container runtime is containerd. The Image is httpd:latest as written, and the Image ID is the full digest of the image, in the form docker.io/library/httpd@sha256:9cf7..., and that digest identifies the exact content that latest pointed to at the time of the pull. Port and Host Port are none, since the manifest declares no ports. The Apache server listens on port 80 inside the container all the same, because declaring containerPort is only documentation and does not open anything. State Running with its start time, Ready True, and Restart Count 0 show a healthy container, and Environment none and the Mounts line show that the only mount is the service account token at /var/run/secrets/kubernetes.io/serviceaccount, in read-only mode, which Kubernetes adds automatically.

The Conditions table lists PodReadyToStartContainers, Initialized, Ready, ContainersReady, and PodScheduled, all True, which are the stages the pod passed through. The Volumes section shows the automatically added projected volume that holds the token, the cluster CA certificate from the configmap kube-root-ca.crt, and the namespace through the downward API, with a token lifetime of 3607 seconds, after which it is renewed automatically. The QoS Class is BestEffort, because the container declares no resource requests or limits. Kubernetes has three quality-of-service classes. Guaranteed means every container has requests equal to limits for CPU and memory, Burstable means some requests or limits are set, and BestEffort means none are set. When a node runs out of memory, BestEffort pods are evicted first, so real workloads should set resources. Node-Selectors is none, so the pod may run on any node. The two Tolerations lines were added automatically. They allow the pod to stay on a node that is not ready or unreachable for 300 seconds before it is evicted. A toleration is the pod's permission to stay on a node that carries a matching taint, and the two taints, not-ready and unreachable, are placed by the cluster on unhealthy nodes.

The Events section is a short timeline of what happened, and it is the first place to look when a pod misbehaves. The scheduler assigned the pod to jump-host, then the kubelet pulled the image httpd:latest, which succeeded in 3.535 seconds for an image of 55,047,884 bytes, about 52 MiB, then created the container, then started it. The container's own start time of 04:09:53 against a creation at 04:09:48 shows that the whole sequence took about five seconds.

<br>
<br>


**Extra Practical Points Worth Remembering**

The first point is the generator method to avoid typing manifests from memory. The command below writes a manifest without creating anything.

```bash
kubectl run pod-httpd --image=httpd:latest --labels="app=httpd_app" \
  --dry-run=client -o yaml > pod.yaml
```

The generated file names the container after the pod, pod-httpd, so the container name must be edited to httpd-container to satisfy this task. The same generator technique works for other kinds, such as kubectl create deployment web --image=nginx --dry-run=client -o yaml. For the exact meaning of every field, use kubectl explain pod.spec.containers.image or kubectl explain pod --recursive.

The second point is that the imperative and declarative styles differ. The commands kubectl run and kubectl create make an object immediately, and the command kubectl apply -f makes the cluster match a file, creating or updating as needed, which allows the manifest to be kept in Git and re-applied. For a simple standalone pod the end result is the same.

The third point is that a pod created this way is bare. No controller watches it, so if the pod or its node dies, nothing recreates it, and deleting it is final. Applications are normally run through a Deployment, which keeps the desired number of identical pods running, replaces failed ones, and updates them gradually. The commands to remove it are kubectl delete -f pod.yaml or kubectl delete pod pod-httpd, and Kubernetes waits for a grace period of 30 seconds by default to let the container stop cleanly.

The fourth point is a way to test the web server. The pod IP is reachable from the node, so curl http://10.22.0.9 from the jump host should return the Apache default page, It works!. From any machine, kubectl port-forward pod/pod-httpd 8080:80 forwards local port 8080 to port 80 of the pod, and then curl http://localhost:8080 works. To expose it to other pods or users permanently, a Service is created, for example kubectl expose pod pod-httpd --port=80, which selects pods by their labels, which is the real purpose of the label app=httpd_app.

The fifth point is troubleshooting by status. The status ContainerCreating means that the image is being pulled or volumes are being prepared. The status ImagePullBackOff, preceded by ErrImagePull, means that the pull failed, usually because of a wrong image name or tag, a registry problem, or missing credentials, and the Events section of describe gives the exact reason. The status CrashLoopBackOff means that the container starts and keeps exiting, and the logs with --previous show why. The status Pending for a long time means that no node is suitable, and the events say so. The commands kubectl get events --sort-by=.metadata.creationTimestamp and kubectl get pod pod-httpd -o yaml show more detail, and the status section of the YAML holds the conditions and container states.

The sixth point concerns the latest tag. It is a moving label, so two pods created weeks apart may run different versions of Apache, and with the pull policy Always, every restart may bring a new version. A fixed tag such as httpd:2.4 or, best of all, a digest such as httpd@sha256:9cf7..., makes the result repeatable. The task asked for latest explicitly, so that is what was used.

The seventh point is about the data store. The notes on how kubectl works say that the API server saves objects in etcd, which is true for a standard cluster. A k3s cluster with one server uses SQLite by default, behind an adapter called kine that speaks the etcd interface, so the flow is identical, but the files differ. In any case, the control plane stores the object first, and only then do the scheduler and kubelet act on it, and none of them talks to the others directly. Each of them watches the API server for changes, which is the pattern behind every Kubernetes controller.

The eighth point is about the pasted kubeconfig. The file shown in the rough notes contains a real private key, and for a real cluster, such a file must never be copied into documents. A leaked client key of an administrator allows complete control until the certificate expires. In a lab it is harmless, but the habit matters, so notes should describe the structure and leave the secret values out.

<br>
<br>


**Key Outcome**

At the end of this task, the cluster has a pod named pod-httpd in the default namespace, running the image httpd:latest in a container named httpd-container, with the label app=httpd_app, in the Running state. The reading of the logs showed the full chain behind one command. Kubectl loads the kubeconfig, fetches and caches the API schemas, discovers the resource types, validates the manifest locally, checks by name whether the object exists, and sends a POST with the manifest converted to JSON and an annotation recording the applied configuration. The API server stores the object with defaults, the scheduler picks the node, the kubelet pulls the image and starts the container through containerd, and the events show each step. A client dry run stops after the existence check, a server dry run goes further through the server's validation without saving, and the kubeconfig file is the single place that defines which cluster, which identity, and which context all of this happens in.
