**Kubernetes Fundamentals: History, Monolith vs Microservices, and the Complete Architecture**

This part builds the foundation for everything that follows in Kubernetes. It covers where Kubernetes came from, why it exists, the two ways of building applications that created the need for it, and then the architecture in detail, component by component, ending with a walk through the diagram and a hands-on session on a real cluster.

<br>
<br>

**The Problem Kubernetes Solves**

A container is a packaged application together with everything it needs to run, and Docker made it easy to create and run one on a single machine. That works well for one container, or for a handful. The difficulty begins when a real system runs dozens or hundreds of containers across many machines. Someone has to decide which machine runs which container. If a container crashes at night, something has to start it again. If a whole machine dies, its containers have to move to another one. If traffic suddenly triples, more copies have to start, and when it falls, the extra copies should stop. When a new version is released, containers have to be replaced gradually, so that users never see downtime. Containers on different machines must find and talk to each other, and passwords and settings must reach them safely. Doing all this by hand, or with shell scripts, is slow and fragile. The software that does it automatically is called a container orchestrator, and Kubernetes is the most widely used one. The word orchestration comes from music, where a conductor coordinates many musicians, each playing a different instrument, so that they sound like one performance. In the same way, Kubernetes coordinates many containers, each doing a different job, so that they behave like one application.

<br>
<br>

**History of Kubernetes**

The story begins inside Google. Google has run enormous services such as Search and Gmail for decades, and in the early 2000s it built an internal system called Borg to run them. Borg took the machines of a data center as one big pool, accepted job descriptions saying what to run and how many copies, and then started those jobs on suitable machines, restarted them when they failed, and moved them around when machines broke. Google later built a second system called Omega to improve on Borg, and the lessons of both went into a third system. In 2014, three Google engineers, Joe Beda, Craig McLuckie, and Brendan Burns, started Kubernetes as an open-source project built on the ideas of Borg, but written from scratch and designed for containers in the way Docker had made popular. It was announced in mid-2014, and version 1.0 was released in July 2015. Borg itself is not the old name of Kubernetes. It is the internal ancestor that Kubernetes learned from, and Borg's existence was only described to the public in a research paper in 2015. The early internal code name of the project was Project Seven, after the Borg character Seven of Nine in Star Trek, which is why the Kubernetes logo has seven spokes.

With the 1.0 release, Google donated Kubernetes to a newly formed neutral organization, the Cloud Native Computing Foundation, usually written CNCF, which is part of the Linux Foundation. A foundation like this owns the project on behalf of the community, so that no single company controls it, and it provides money, legal support, and events. Kubernetes became the first project to graduate in the CNCF, in 2018, and graduation means that a project is mature, widely used, and well governed. Other CNCF graduated projects that appear later in a DevOps career include Prometheus for monitoring, Helm for packaging Kubernetes applications, Argo CD for continuous delivery, and containerd, the container runtime that most clusters use.

The name Kubernetes comes from Greek and means helmsman, the person who steers a ship. The logo is a ship's wheel, and this connects to Docker, whose logo is a whale carrying containers on its back like a cargo ship. Docker provides the ships and the cargo, and Kubernetes is the captain who steers the fleet. Since the word is long, it is often written K8s, which means K, then eight letters, then s, and it is pronounced Kates.

**Why Kubernetes Is Worth Learning**

Modern companies build applications as many small services, and that style needs an orchestrator. Kubernetes has become the standard, and it is offered as a managed service by every major cloud, namely EKS on AWS, GKE on Google Cloud, and AKS on Azure. Because of this, knowledge of Kubernetes is requested in most DevOps, site reliability, and platform engineering job descriptions, and there are well-known certifications such as CKA, the Certified Kubernetes Administrator, and CKAD, for application developers. The skills transfer between companies, because the same objects and commands work on every cluster.

**Monolithic Architecture**

A monolithic application is one single program, built from one codebase, deployed as one unit. All features live inside it, and they run in the same process on the same server. The word monolith means one big stone. A supermarket is a good comparison, because one large building sells shampoo, vegetables, clothes, and electronics, under one roof, with one management and one billing system.

Consider an online shop called ShopEasy with these features: user registration and login, a product catalog, a shopping cart, orders, and payment. In the monolithic version it is one project, for example a Java Spring Boot application, with the folders for these features inside a single codebase and a single database.

```text
shopeasy/
├── src/main/java/com/shopeasy/
│   ├── user/        (register, login)
│   ├── catalog/     (products, search)
│   ├── cart/
│   ├── order/
│   └── payment/
├── pom.xml          (one build file for everything)
└── target/shopeasy.jar   (one deployable file)
```

The build produces one file, shopeasy.jar, and that is what runs on the server. All five features share one database, and one feature calls another simply by calling a method inside the same program. For instance, when an order is placed, the order code calls paymentService.charge(...) directly, in the same memory, in microseconds.

This design has real advantages, and it should not be dismissed. It is simple to start, simple to run on a laptop, simple to test, and simple to deploy, since there is one thing to copy. A database transaction can cover several features at once, so either everything happens or nothing does. Calls between features are fast and cannot fail because of a network problem. For a small team or a new product, a monolith is often the right choice.

The problems appear as the application and the team grow. A small change, such as fixing a typo in the catalog, requires building, testing, and deploying the whole application again, and a mistake in that release can break features that were not touched. A bug or a memory leak in one feature, for example the payment code, can crash the whole process, so the entire shop goes down, including login and browsing. Scaling is wasteful. If the catalog gets heavy traffic during a sale, the only way to give it more power is to run more copies of the entire application, including the rarely used parts, which costs more servers than necessary. The whole codebase must use one programming language and one framework version. A big codebase becomes hard to understand, build times grow, and many developers editing the same repository slow each other down.

**Microservices Architecture**

In a microservices architecture the same application is split into many small, independent services, and each service does one business job, has its own codebase, owns its own data, and is deployed on its own. This is like replacing the big supermarket with separate specialist shops, a clothes shop, a shoe shop, a vegetable shop, and a grocery shop. If the shoe shop closes for repairs, the others keep serving customers.

ShopEasy becomes five services.

```text
user-service      (register, login)             own database: users
catalog-service   (products, search)            own database: products
cart-service                                    own database: carts (e.g. Redis)
order-service                                   own database: orders
payment-service                                 own database: payments
```

Each service is its own project and its own container image. They talk to each other over the network, usually with HTTP requests, in the REST style, or with gRPC, a faster binary protocol, or by sending messages through a queue such as Kafka or RabbitMQ. A REST call is simply a request to a web address, so when an order is placed, the order service sends a request to the payment service, for example POST http://payment-service:8080/charge. In front of all services there is typically an API gateway, a single entry point that receives requests from browsers and mobile apps and forwards each to the right service, and that can also handle login checks and rate limits.

The benefits follow directly. A change to the catalog means building and deploying only the catalog service, so releases are small and fast, and teams can release independently, several times a day. A failure is contained. If the payment service crashes, users can still browse and fill carts, and only checkout is affected, and with good design even that can be retried later. Scaling is precise, because during a sale you can run twenty copies of the catalog service and two copies of the payment service, paying only for what is needed. Each service can use the best technology for its job, such as Java for orders, Python for recommendations, and Go for the gateway. A small team can own one service completely.

The costs must be understood just as clearly. A system of many services is a distributed system, and the network between them can fail or be slow, so every call needs timeouts and retries. Data is spread across many databases, so a transaction that spans services cannot be a simple database transaction, and patterns such as sagas, which are sequences of local steps with compensating actions, are needed. Finding a problem is harder, since one user request passes through many services, which is why tools for centralized logging, metrics, and distributed tracing become necessary. There are many more things to deploy, configure, secure, and monitor. A microservice setup for a tiny application is often more work than it is worth.

**Why Microservices Lead to Kubernetes**

Each microservice runs in containers, and a real system has dozens of services, each with several copies, which is hundreds of containers. They must be placed on machines, restarted on failure, scaled up and down, updated one by one without downtime, and able to find each other even though their addresses keep changing. That is exactly the list of problems at the start of these notes, and Kubernetes provides the answers in a uniform way. As companies moved from monoliths to microservices, the demand for Kubernetes grew with them. A single Docker container, by itself, is like a small startup in which one person does everything, while Kubernetes is like the organization of a large multinational company, with roles, managers, and processes that let it grow without falling apart. The architecture below is that organization.

**What Kubernetes Provides**

The core capabilities are worth listing in one paragraph, since each is a reason for a component described later. Kubernetes schedules containers onto machines according to the resources they need. It heals itself, by restarting failed containers, replacing pods on dead nodes, and removing containers that fail their health checks. It scales applications manually or automatically, based on measured load. It performs rolling updates, which replace old versions with new ones gradually, and it can roll back to the previous version when something goes wrong. It provides service discovery and load balancing, so that a stable name leads to a changing group of containers. It manages configuration and secrets separately from container images, and it attaches storage to containers. All of this works on a declarative model. You describe the desired state, for example three copies of this container, and Kubernetes keeps working to make the real state match, continuously, and not just once.

**Cluster, Node, Control Plane, and Worker Node**

A node is a machine, physical or virtual, that is part of Kubernetes, and the word node simply means a server in this context. A cluster is a group of nodes managed together as one system. With Kubernetes you do not manage servers one by one. You manage the cluster, and Kubernetes decides which node runs what. A cluster has two kinds of nodes, and the difference between them is the heart of the architecture.

The control plane, which older material calls the master, is the brain of the cluster. It makes decisions, keeps records, and responds to commands, and it normally does not run the user's application containers. The worker nodes are the muscle. They run the actual application containers, grouped in pods. The company comparison helps here. The head office of a company, with its management, records, and planning, does not produce the company's products, but it decides what the branch offices do. The branch offices are where the real work happens. A cluster is the whole company, the control plane is the head office, and each worker node is a branch office. If someone asks where the application containers run, the correct answer is on the worker nodes and not on the control plane. The term master node has been replaced in the official documentation by control plane node, and the diagram below still uses the old word.

**The Control Plane Components**

The first component is the API server, called kube-apiserver. It is the front door of the cluster and the only component that every other part talks to. An API, an Application Programming Interface, is a defined way for one program to talk to another, and you cannot talk to the inside of a server directly, so you send requests to its API. The Kubernetes API server exposes a REST API over HTTPS, normally on port 6443, and every operation in the cluster, whether a command from you, a decision of the scheduler, or a report from a node, is an HTTPS request to it. When a request arrives, the API server first authenticates it, which means it verifies who is calling, using certificates, tokens, or other methods. Then it authorizes it, which means it checks whether that identity is allowed to do that action, usually through RBAC, role-based access control. Then admission controllers inspect and may modify or reject the request, for example to apply default values or enforce policies. Finally the object is validated and stored. The API server is stateless, since it keeps nothing itself, which is why several copies can run behind a load balancer for high availability.

The second component is etcd. It is a distributed key-value database. A key-value store keeps data as pairs of a name, the key, and its content, the value, like a dictionary, so the object for a pod might be stored under the key /registry/pods/default/pod-httpd, and its value is the whole pod definition. Everything that Kubernetes knows is in etcd, namely every pod, deployment, secret, config, and node status, and so etcd is the single source of truth of the cluster. It is distributed because a production cluster runs three or five copies of it, which agree on every change using the Raft consensus algorithm. Raft makes the members elect a leader and accept a change only when a majority, called a quorum, has stored it. With three members, the cluster survives the loss of one, and with five, the loss of two, which is why odd numbers are used. Only the API server reads and writes etcd. Other components never touch it directly. Two practical rules follow. Backups of etcd are the backup of the cluster, and they are taken with etcdctl snapshot save. And secrets are stored in etcd only encoded in base64, which is not encryption, so encryption at rest should be switched on in the API server configuration for real clusters.

The third component is the scheduler, kube-scheduler. When a pod is created, it has no node yet, and the scheduler's only job is to choose one. It works in two phases. First, filtering removes nodes that cannot run the pod, for example nodes with too little free CPU or memory, nodes that do not match the pod's node selector, or nodes with a taint that the pod does not tolerate. A taint is a mark on a node that repels pods, and a toleration is a pod's permission to ignore a particular taint. Second, scoring ranks the remaining nodes, preferring for example a node that already has the image, or a node that spreads the replicas across zones. The pod goes to the highest-scoring node. The scheduler does not start anything. It only records its decision by setting the pod's node name through the API server, and it is the kubelet on that node that acts on it. In the company analogy, the scheduler is the department that decides which branch office should take a new project.

The fourth component is the controller manager, kube-controller-manager. A controller is a loop that watches the current state of some objects through the API server, compares it with the desired state, and takes action to reduce the difference. This is called reconciliation. A home thermostat is the usual example. You set 22 degrees, which is the desired state, it measures the room, the current state, and switches the heater on or off to close the gap, forever. The controller manager is one program that runs many such controllers. The ReplicaSet controller makes sure that the right number of pod copies exists, creating new ones when pods disappear and removing extras. The Deployment controller manages rolling updates. The Node controller watches the heartbeats of nodes and marks nodes as not ready when they stop responding, and eventually evicts their pods. The Job controller runs tasks to completion, the EndpointSlice controller keeps the list of pod addresses behind each service, and the ServiceAccount controller creates default identities in new namespaces. It is the project manager that constantly checks whether reality matches the plan, and it is the reason a deleted pod of a Deployment comes back.

An optional fifth component is the cloud controller manager. It contains the controllers that talk to a cloud provider, for example to create a cloud load balancer when you ask for a service of type LoadBalancer, or to learn about the virtual machines behind nodes. On a cluster that runs on your own hardware, it is absent.

**The Worker Node Components**

The kubelet is the agent that runs on every node, and unlike most components it runs as an ordinary service on the machine, started by systemd, and not as a pod. It registers the node with the API server, then watches the API server for pods assigned to its node. When it finds one, it makes it real. It asks the container runtime to pull the images and start the containers, mounts the volumes, and then keeps checking the health of the containers using probes. A liveness probe asks whether the container is still alive, and if not, the kubelet restarts it. A readiness probe asks whether the container is ready to receive traffic, and a startup probe protects slow-starting applications. The kubelet reports the status of the pods and of the node itself back to the API server, including regular heartbeats. If a worker node stops sending heartbeats, the node controller notices and the pods are rescheduled elsewhere. The kubelet is the local manager of a branch office, who makes sure that the assigned work is actually done and reports back to headquarters.

The container runtime is the software that actually runs containers. The kubelet talks to it through a standard interface called the CRI, the Container Runtime Interface, so any runtime that implements it can be used. The common runtimes are containerd and CRI-O. Early Kubernetes used Docker directly, through a compatibility layer called dockershim, which was removed in version 1.24, so a current cluster uses containerd or CRI-O instead. Images built with Docker still run unchanged, because both follow the same OCI image standard. In the earlier pod lab, the output of describe showed a container ID starting with containerd://, which reveals the runtime.

The kube-proxy is a network component on every node. Pods are short-lived and their IP addresses change, so clients cannot rely on them. A Service is a Kubernetes object that provides one stable virtual IP address and a DNS name in front of a changing group of pods. The kube-proxy watches the API server for services and for the pods behind them, and programs the node's network rules, using iptables by default, or IPVS or nftables, so that traffic sent to the service address is spread across the healthy pods. It is not a program that carries every packet itself. It sets up rules and the Linux kernel does the forwarding. The diagram labels it as the service proxy.

The pods themselves are the orange boxes. A pod is the smallest unit that Kubernetes runs, and it wraps one or more containers that share a network address and storage, as explained in the pod notes.

**Add-ons and the Network**

Some components are not part of the core binaries, but nearly every cluster needs them. The most important is the network plugin. Kubernetes defines the networking rule, that every pod gets its own IP address and every pod can reach every other pod directly, on any node, without address translation, but it does not implement it. The implementation is a CNI plugin, where CNI is the Container Network Interface, a standard for plugins that connect pods to the network. Well-known plugins are Calico, Flannel, and Cilium, and the diagram mentions Weave Net, which was also popular but is no longer actively maintained. The plugin creates a virtual network spanning all nodes, often by tunneling the traffic between nodes, and without it, nodes stay in the not-ready state and pods cannot start. In the lab output, the pod IP was 10.22.0.9, which comes from the pod network range, and the service address was 10.43.0.1, from the separate service range.

Another near-universal add-on is CoreDNS, the cluster's DNS server, which runs as pods. It lets a pod reach the payment service simply as payment-service, or in full as payment-service.default.svc.cluster.local, so the microservices of ShopEasy can find each other by name. Other add-ons include the metrics server, which supplies the data for kubectl top and for autoscaling, an ingress controller for HTTP routing from outside, and a dashboard.

**kubectl**

The command-line tool kubectl is how people talk to the cluster. It is only a client. It reads the kubeconfig file, which contains the API server address and the credentials, converts each command into an HTTPS request to the API server, and prints the response. So a command like kubectl get pods is really a GET request to /api/v1/namespaces/default/pods, which the earlier logs with -v=8 showed in detail. Because kubectl needs nothing but network access to the API server, it can run on a laptop and control a cluster anywhere.

**Reading the Architecture Diagram**

The picture shows the Kubernetes logo on the left and the architecture on the right. The large box on the left is the Master, which today is called the control plane. Inside it are four items. The API server is in the middle, and the Scheduler, etcd, and the Controller manager surround it, each with a double-headed arrow to the API server and with no arrows between each other. This layout carries the most important rule of the design, namely that the components do not talk to each other directly. Each of them talks only to the API server, and the API server is the only door to etcd. Whenever a component wants to know something, it asks the API server, and when it wants to change something, it tells the API server.

Above the control plane is kubectl, with a line going down into the API server. That is the administrator's route in. The command goes to the API server, and from there the rest follows.

On the right are the nodes, drawn as stacked boxes, because a cluster has many. The visible node contains the Kubelet at the top, with orange boxes beside it, which are the pods, and the Service proxy at the bottom. The API server has double-headed arrows to the kubelet and to the service proxy, since these agents both report to it and receive their instructions from it. On the far right, a user is connected by a line to the service proxy. This is a simplification. An outside user reaches the application through a Service, and the kube-proxy rules on the nodes forward that traffic to the pods, but in practice the entry is usually a NodePort, a cloud load balancer, or an Ingress, and the user does not talk to the proxy as a program. The idea shown is correct, that pods are reached through the service layer, and not directly.

The wide arrow along the bottom is the CNI network, with the examples Weave Net and Calico. It spans both the control plane and the nodes, to show that every machine in the cluster is connected through the pod network, which is what lets pods on different nodes reach each other.

**What Happens When You Run kubectl apply**

Following one request through the system shows how the components cooperate. Suppose you apply a Deployment that asks for three copies of a web application. The following steps happen.

kubectl reads the YAML, converts it to JSON, and sends a request to the API server. The API server authenticates and authorizes the request, runs the admission controllers, validates the object, and writes it to etcd. At this moment, the Deployment exists only as stored data, and nothing is running. The Deployment controller, which is watching the API server, notices the new Deployment and creates a ReplicaSet object for it. The ReplicaSet controller notices the new ReplicaSet and sees that it wants three pods and has none, so it creates three pod objects. These pods are stored in etcd without any node assigned. The scheduler, watching for pods with no node, picks a node for each and updates each pod with its node name. The kubelet on each chosen node, watching for pods assigned to it, sees the new pod, asks the container runtime to pull the image and start the container, and asks the CNI plugin to give the pod its network. It then reports the pod as running to the API server, which records the status in etcd. If a Service exists, the EndpointSlice controller adds the new pod addresses to it, and kube-proxy on every node updates its network rules, so traffic reaches the new pods.

The mechanism behind all this is called watch. A component opens a long-lived request to the API server and asks to be told whenever objects of some type change. This is how every part reacts within milliseconds without constant polling, and it is why a single API server is enough to coordinate the whole system. After that, the loops never stop. If one pod crashes, the kubelet reports it, the ReplicaSet controller sees only two pods where three are wanted, and it creates a new one, and the same chain runs again. This is self-healing, and it is nothing more than reconciliation loops.

**The Main Kubernetes Objects**

A few objects appear in every cluster, and they build on each other. A Pod runs containers. A ReplicaSet keeps a set number of identical pods running. A Deployment manages ReplicaSets, and adds rolling updates and rollbacks, and it is how most stateless applications are run. A Service gives a stable address and name to a group of pods, chosen by label selectors, which is why labels matter. A label is a key and value attached to an object, such as app=catalog, and a selector finds all objects with a matching label. A Namespace divides one cluster into virtual sections, for example dev, test, and prod, or one per team, with separate names and separate quotas. A ConfigMap holds non-secret configuration, and a Secret holds sensitive data, and both are provided to pods as environment variables or files, so that images stay the same across environments. Storage is provided through a PersistentVolume, which is a piece of storage in the cluster, and a PersistentVolumeClaim, which is a pod's request for storage, which connects to the EBS-style disks of the cloud notes. Other workload types include the StatefulSet for databases that need stable identity and storage, the DaemonSet for one pod per node, such as log collectors, and the Job and CronJob for tasks that run to completion or on a schedule. An Ingress routes outside HTTP traffic to services based on hostnames and paths.

For ShopEasy, each microservice would have its own Deployment and its own Service, in one namespace, and an Ingress at the front.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog-service
spec:
  replicas: 5
  selector:
    matchLabels:
      app: catalog
  template:
    metadata:
      labels:
        app: catalog
    spec:
      containers:
      - name: catalog
        image: shopeasy/catalog:1.4
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: catalog-service
spec:
  selector:
    app: catalog
  ports:
  - port: 80
    targetPort: 8080
```

The Deployment asks for five copies of the catalog service, using the template to describe each pod. The selector tells the Deployment which pods belong to it, and it must match the template's labels. The Service selects the same pods by the label app=catalog, and gives them one stable name, catalog-service, which other services use. The payment service would have a similar Deployment with replicas: 2, and this is the precise, independent scaling that a monolith cannot provide.

**Seeing the Architecture on a Real Cluster**

These commands show the components described above.

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl get --raw='/readyz?verbose'
kubectl api-resources | head -20
kubectl version
```

The first prints the addresses of the API server and CoreDNS. The second lists the nodes with their roles, internal IPs, kubelet versions, operating systems, and container runtimes. The third shows the system pods, which on a kubeadm-built cluster include kube-apiserver, etcd, kube-scheduler, kube-controller-manager, kube-proxy, CoreDNS, and the CNI plugin pods. The control plane components appear as pods named after the node, because kubeadm runs them as static pods, which are pods defined by files in /etc/kubernetes/manifests on the control plane node and started directly by the kubelet, even before the API server exists. This is how Kubernetes bootstraps itself. The fourth command asks the API server for the health of its internal checks, including etcd. The fifth lists all object types that the cluster knows, with their short names and whether they belong to a namespace, and kubectl explain pod.spec shows the fields of any of them.

The lab cluster from the pod exercise is a lightweight distribution, which appears to be k3s, where the API server, scheduler, controller manager, and kubelet run inside a single program, with an embedded datastore instead of a separate etcd, and the one node, jump-host, does both control plane and worker duties. The roles are the same, only the packaging differs, so kubectl get pods -n kube-system will not list a kube-apiserver pod there.

To watch the architecture work, try the following sequence.

```bash
kubectl create deployment web --image=nginx:1.27 --replicas=3
kubectl get pods -o wide
kubectl delete pod <one-of-the-pod-names>
kubectl get pods -w
kubectl scale deployment web --replicas=5
kubectl set image deployment/web nginx=nginx:1.27.1
kubectl rollout status deployment/web
kubectl rollout undo deployment/web
kubectl expose deployment web --port=80
kubectl get events --sort-by=.metadata.creationTimestamp
```

After the first command, three pods run, and the NODE column shows where the scheduler placed them. After one pod is deleted, the watch output shows a replacement appearing within a second or two, because the ReplicaSet controller saw two pods instead of three. The scale command changes the desired count, and the controller reconciles. The image change starts a rolling update, in which new pods start and old ones stop gradually, and the undo command returns to the previous version. The expose command creates a Service. The events list is the story told by the scheduler, kubelet, and controllers, in order, and it is the best teacher of the flow described above.

**High Availability, Managed Services, and Ways to Practice**

A single control plane node is a single point of failure. A production cluster runs at least three control plane nodes, each with its own API server, scheduler, and controller manager, behind a load balancer for the API servers. The schedulers and controller managers use leader election, so that only one copy is active at a time and the others are ready to take over. The etcd members run on the same nodes, which is called the stacked topology, or on separate machines, called the external topology. Worker nodes are added in as many numbers as needed. On managed services such as EKS, GKE, and AKS, the provider runs and upgrades the control plane, and the customer pays for and manages only the worker nodes, or even none in the serverless modes. To practice, minikube and kind create a small cluster on a laptop, k3s installs a light cluster on a single server, and kubeadm builds a cluster the standard way, with a control plane node and workers, which is the best way to understand the components, since it shows each one.

**How to Draw and Explain the Architecture in an Interview**

Draw two large boxes, the control plane on the left and the worker nodes on the right. In the control plane, put the API server in the centre, and attach to it the scheduler, the controller manager, and etcd. Above it, draw kubectl with an arrow to the API server. In the worker box, draw the kubelet, the container runtime, kube-proxy, and the pods, with arrows between the API server and the kubelet and kube-proxy. Draw a wide bar under both boxes labelled with the CNI network. Then explain it in the order of a request. The user runs kubectl, which calls the API server. The API server authenticates the request and stores the object in etcd. The scheduler sees an unassigned pod and chooses a node. The kubelet on that node starts the containers through the runtime. The controller manager keeps reconciling the actual state with the desired one. Kube-proxy and the CNI network make the pods reachable. Finish with the principle that all components talk only through the API server.

**Corrections and Extra Points Worth Remembering**

The first correction concerns the history. Kubernetes was not the renamed Borg. Borg was Google's internal system from the early 2000s, and Kubernetes, begun in 2014, is a new open-source project that carries its ideas, and its first code name was Project Seven. The website crashing story is also a simplification, since Borg was built to run Google's huge workloads efficiently and reliably, and not to fix one website.

The second correction is the word master. Official documentation now says control plane, and the term master node survives in older diagrams, like the one here.

The third is that containers are not necessarily Docker containers. Kubernetes runs any OCI container through a CRI runtime, normally containerd, so saying that Kubernetes runs Docker containers is true only for the images, and not for the engine.

The fourth is the user's route to the pods. Outside traffic does not go to the API server and certainly not to the kubelet. The API server is for administrators and components, and application users reach pods through a Service, a NodePort, a load balancer, or an Ingress. In the other direction, a few commands, such as kubectl logs and kubectl exec, make the API server connect to the kubelet on port 10250, so that arrow in the diagram goes both ways in practice.

The fifth is port knowledge, which helps with firewalls. The API server uses 6443, etcd uses 2379 for clients and 2380 between members, the kubelet uses 10250, the scheduler 10259, the controller manager 10257, and NodePort services use the range 30000 to 32767.

The sixth is that the pods of a Deployment are cattle and not pets. Their names and addresses are disposable, so applications should never depend on one pod's IP, state should live in databases or volumes, and the stable names come from Services.

The seventh is a decision rule on architecture. Microservices solve organizational and scaling problems, and they create operational ones. A new product with a small team usually does best as a well-structured monolith, split later along the boundaries that have proved themselves, and Kubernetes can run both styles, since a monolith is simply one Deployment.

**Key Outcome**

Kubernetes is an orchestrator that was created at Google from the lessons of Borg, released in 2014, and handed to the CNCF. It exists because splitting a monolith into microservices multiplies the number of containers that have to be placed, healed, scaled, updated, and connected. A cluster has a control plane that decides and records, made of the API server, etcd, the scheduler, and the controller manager, and worker nodes that run the pods, each with a kubelet, a container runtime, and kube-proxy, all connected by a CNI network. Every component talks only to the API server, kubectl is just a client of that API, and the whole system works by continuous reconciliation of the desired state stored in etcd against the real state of the cluster.
