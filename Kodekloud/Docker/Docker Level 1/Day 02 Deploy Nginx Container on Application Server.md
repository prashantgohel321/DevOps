**Docker Day 2: Running an Nginx Container and Understanding What Happens Behind the Scenes**

Once the Docker environment is ready, the next step is to run a real containerized application. The task here is to deploy a lightweight Nginx web server. This is the "Hello, World" of the container world, and it shows the basic Docker workflow of pulling a pre-built image from a registry and running it as a live, isolated container. These notes go beyond the command itself. They also cover how to find the right image and tag, what an image contains, and what Docker changes on the server when an image is pulled and a container is started.

**The Task**

On App Server 1, a container has to be created from the official Nginx image. The image must be nginx with the alpine tag, the container must be named nginx_1, and it must be left in a running state.

**The Solution and Command Breakdown**

The whole task is done with a single docker run command, followed by a verification step.

```bash
sudo docker run -d --name nginx_1 nginx:alpine
```

The word docker run is the main command for creating and starting a container from an image. The -d flag means detached, so the container runs in the background and the terminal prompt comes back immediately. Without it, the terminal stays attached to the container's output. The --name nginx_1 flag gives the container a custom name, which is easier to remember than the random name Docker would otherwise generate. The last part, nginx:alpine, names the image. Here nginx is the image name, and alpine is the tag, which points to a specific variant of that image. If no tag is written, Docker uses the tag latest. The sudo is needed because only root, or members of the docker group, may talk to the Docker daemon.

The docker run command is really three actions combined. It pulls the image if it is not present locally, which is the equivalent of docker pull. It then creates the container, which is docker create, and finally starts it, which is docker start. The message Unable to find image locally followed by the pull progress is the first action happening automatically.

To verify, list the running containers.

```bash
sudo docker ps
```

The output shows a container ID, the image nginx:alpine, the command "/docker-entrypoint.…", the creation time, the status Up, the port 80/tcp, and the name nginx_1. The name ps comes from the Linux process status command, and by default it shows only running containers, while docker ps -a shows stopped ones too.

**Common Pitfalls and Solutions**

The first pitfall is forgetting the -d flag. The terminal then seems to hang and shows the Nginx log output, and the prompt does not come back. Pressing Ctrl+C is forwarded by the Docker client to the container's main process, which stops the container. The stopped container still exists and still owns the name, so it has to be removed with docker rm nginx_1 before running the command again with -d. A handy option for temporary containers is --rm, which removes the container automatically when it stops.

The second pitfall is the error saying the container name is already in use. Container names must be unique on a host, even when the older container is stopped. The old one must be removed with docker rm nginx_1 first, or a different name must be chosen.

The third pitfall is a permission error about connecting to the Docker daemon socket. This means the command was run without sudo by a user who is not allowed to use Docker. Adding a user to the docker group removes the need for sudo, but it should be done carefully, because membership of that group is effectively equivalent to root access on the machine.

**Why This Matters, and Image Versus Container**

This task shows the central benefit of Docker, which is effortless and repeatable deployment. Without Docker, running Nginx means installing the package, handling its dependencies, and editing system files. With Docker, one command runs a fully working, pre-configured web server built by the Nginx maintainers and shared through Docker Hub. The Nginx that runs in this container is identical to the one anyone else gets with the same command, and this removes the classic problem of software working on one machine and failing on another.

The most important concept in Docker is the difference between an image and a container. An image is a read-only template that holds the application, its libraries, and its dependencies. On its own it does nothing, just like a house plan lying on a table. A container is a running instance created from that image, like the actual house built from the plan. One image can produce many containers, and each one is a separate, isolated environment.

**Finding the Right Image**

Before pulling an image, its exact name has to be found, and Docker provides a search command for that.

```bash
docker search nginx
```

The output has four columns, namely NAME, DESCRIPTION, STARS, and OFFICIAL. The first result, nginx, has the OFFICIAL mark [OK] and a very high star count, which means it is the official image maintained under Docker's Official Images program. Names with a slash, such as ubuntu/nginx or linuxserver/nginx, follow the pattern publisher/image and are published by companies or individuals. They may be good, but they are not the official image, so the official one is usually the safest choice. The search can be narrowed with filters, for example docker search --filter is-official=true nginx, and the number of results can be changed with --limit.

The search command lists repositories only, and it cannot show the tags available inside a repository. The tags can be seen on the Docker Hub website at hub.docker.com/_/nginx, or directly from a Linux machine through the Docker Hub API.

```bash
curl -s "https://hub.docker.com/v2/repositories/library/nginx/tags?page_size=100" | jq -r '.results[].name'
```

This command works as follows. The -s flag of curl makes it silent, so progress messages do not mix with the data. In the URL, library is the namespace that Docker Hub uses for all official images, and page_size=100 asks for 100 tags in one response. The API returns JSON, and jq picks out the name of each item in the results list, where -r prints the names as raw text without quotation marks. The API returns tags in pages, so more than 100 tags need the next field in the response to fetch the following page. A short way to remember the difference is that docker search finds image repositories, and the Docker Hub API finds the available tags.

The tag names in the output follow a pattern. The tags latest, stable, and mainline are floating names that move to newer builds over time. Nginx has two release lines, and by its convention an even minor version is the stable line, which receives only critical fixes, while an odd minor version is the mainline, which receives new features. So 1.30.9 belongs to the stable line and 1.31.11 to the mainline. Tags such as 1.31.11, 1.31, and 1 are progressively less specific, and a more specific tag changes less often. The suffixes describe the variant. The word alpine means the image is based on Alpine Linux, a very small distribution. The suffix alpine-slim is an even smaller build with fewer modules, and alpine3.24 pins the Alpine version itself. The word trixie is the codename of Debian 13, so those tags are built on Debian. The suffixes perl and otel mean the image includes the Perl module or the OpenTelemetry module for tracing. The latest tag is only a name that the maintainers choose to update, so it is not a guarantee of anything special.

**Looking Inside an Image**

After the image is pulled, the local images can be listed.

```bash
docker images
```

It shows the repository, tag, image ID, creation time, and size. In this case nginx:alpine is only 69 MB, which shows why Alpine-based images are popular. Alpine uses a small C library called musl, the apk package manager, and a minimal BusyBox shell at /bin/sh, so bash is not present by default.

To see how the image was built, use docker history.

```bash
docker history nginx:alpine
```

```bash
[root@stapp01 ~]# docker history nginx:alpine
IMAGE          CREATED       CREATED BY                                      SIZE      COMMENT
1ee6c31b8203   4 hours ago   RUN /bin/sh -c set -x     && apkArch="$(cat …   50.1MB    buildkit.dockerfile.v0
<missing>      4 hours ago   ENV ACME_VERSION=0.4.2                          0B        buildkit.dockerfile.v0
<missing>      4 hours ago   ENV NJS_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      4 hours ago   ENV NJS_VERSION=1.0.2                           0B        buildkit.dockerfile.v0
<missing>      4 hours ago   CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      4 hours ago   STOPSIGNAL SIGQUIT                              0B        buildkit.dockerfile.v0
<missing>      4 hours ago   EXPOSE map[80/tcp:{}]                           0B        buildkit.dockerfile.v0
<missing>      4 hours ago   ENTRYPOINT ["/docker-entrypoint.sh"]            0B        buildkit.dockerfile.v0
<missing>      4 hours ago   COPY 30-tune-worker-processes.sh /docker-ent…   4.62kB    buildkit.dockerfile.v0
<missing>      4 hours ago   COPY 20-envsubst-on-templates.sh /docker-ent…   3.03kB    buildkit.dockerfile.v0
<missing>      4 hours ago   COPY 15-local-resolvers.envsh /docker-entryp…   389B      buildkit.dockerfile.v0
<missing>      4 hours ago   COPY 10-listen-on-ipv6-by-default.sh /docker…   2.14kB    buildkit.dockerfile.v0
<missing>      4 hours ago   COPY docker-entrypoint.sh / # buildkit          1.62kB    buildkit.dockerfile.v0
<missing>      4 hours ago   RUN /bin/sh -c set -x     && addgroup -g 101…   10.5MB    buildkit.dockerfile.v0
<missing>      4 hours ago   ENV DYNPKG_RELEASE=1                            0B        buildkit.dockerfile.v0
<missing>      4 hours ago   ENV PKG_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      4 hours ago   ENV NGINX_VERSION=1.31.11                       0B        buildkit.dockerfile.v0
<missing>      4 hours ago   LABEL maintainer=NGINX Docker Maintainers <d…   0B        buildkit.dockerfile.v0
<missing>      4 weeks ago   CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      4 weeks ago   ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /…   8.43MB    buildkit.dockerfile.v0
```

Each row is one instruction of the Dockerfile that built the image, with the newest at the top and the oldest at the bottom. Reading from the bottom, the first row is the Alpine base, added by ADD alpine-minirootfs-3.24.4-x86_64.tar.gz, which contributes 8.43 MB. Then comes CMD ["/bin/sh"] with size 0B. Higher up, there is a RUN instruction of 10.5 MB that creates the nginx user and group, verifies the Nginx signing key, and installs Nginx. Then follow small COPY instructions for the entrypoint scripts, measured in bytes or kilobytes, and then ENTRYPOINT, EXPOSE, STOPSIGNAL, and CMD. At the top is the final RUN of 50.1 MB, which installs the optional Nginx modules plus curl and certificates.

Two things in this output deserve explanation. The first is the size of 0B on rows such as ENV, CMD, LABEL, EXPOSE, ENTRYPOINT, and STOPSIGNAL. These instructions only change the image's configuration metadata and do not add files, so they create no filesystem layer. Only RUN, COPY, and ADD create layers with content. Adding the sizes, roughly 50.1 + 10.5 + 8.43 MB plus a few kilobytes, gives about 69 MB, which equals the image size. The second is the value <missing> in the IMAGE column. It is normal, and it only means that the intermediate steps were built elsewhere, and only the final image is stored locally with an ID.

The full text of each instruction is cut short in the normal view. Adding --no-trunc and a format shows the complete commands.

```bash
docker history --no-trunc --format '{{.CreatedBy}}' nginx:alpine
```

The full commands are a good way to learn how official images are made. The main RUN downloads Nginx's signing key and checks its SHA-512 checksum before trusting it, adds the nginx.org package repository, and installs Nginx with its dependencies. On processor types for which no prebuilt package exists, the same step builds Nginx from source after verifying a checksum. At the end it creates symbolic links from /var/log/nginx/access.log to /dev/stdout and from error.log to /dev/stderr. This is how docker logs works for Nginx, because everything written to those files goes to the container's standard output, which Docker captures. It also creates the folder /docker-entrypoint.d.

For a complete technical description, use docker inspect.

```bash
docker inspect nginx:alpine
```

<details>
<summary>docker inspect nginx:alpine</summary>
<code>
[root@stapp01 ~]# docker inspect nginx:alpine
[
    {
        "Id": "sha256:1ee6c31b82039c826580f846927c8a7150b5a7f828225f033abbef92b2e9c10a",
        "RepoTags": [
            "nginx:alpine"
        ],
        "RepoDigests": [
            "nginx@sha256:15306c4d74667b1bc983f3683fd35331b2eceb1325c860df6905b568b3a0ebbb"
        ],
        "Parent": "",
        "Comment": "buildkit.dockerfile.v0",
        "Created": "2026-12-09T21:18:33.198352844Z",
        "DockerVersion": "",
        "Author": "",
        "Config": {
            "Hostname": "",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.31.11",
                "PKG_RELEASE=1",
                "DYNPKG_RELEASE=1",
                "NJS_VERSION=1.0.2",
                "NJS_RELEASE=1",
                "ACME_VERSION=0.4.2"
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "Image": "",
            "Volumes": null,
            "WorkingDir": "/",
            "Entrypoint": [
                "/docker-entrypoint.sh"
            ],
            "OnBuild": null,
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGQUIT"
        },
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 69040070,
        "GraphDriver": {
            "Data": {
                "LowerDir": "/var/lib/docker/overlay2/46bdd82f3c73ac8502c566d82e340ebf4a1d13379886d373a06cc7fe130a6f2d/diff:/var/lib/docker/overlay2/79f82f4f82f065afd32ac57923a92b6a4d47232f8c4b2104d1a301e0aa1613d0/diff:/var/lib/docker/overlay2/0e8e2f24ba8d2871272103f26aadfe04f6d319dcd9e5a97aa31c5fbaa07f1156/diff:/var/lib/docker/overlay2/aea85efa6d92e80e1cbb275250e71420750c61795556463ae76a525f453ad820/diff:/var/lib/docker/overlay2/791080bc60bb52ff754dff885f2a987d1206c7818ad4e18363e5c5e20d4df54c/diff:/var/lib/docker/overlay2/931f5f0228ce295c7360afc1aa747eb1a6aec031729184aebdcbd822da68085d/diff:/var/lib/docker/overlay2/f8cf478aead52d24fcf84c3c9ea0dcfe06374c9bb9ec9cbf04b557e7c04fc97f/diff",
                "MergedDir": "/var/lib/docker/overlay2/5835436474ae068d546b11a6c9ef078b4717274b331450c1da18613635be809b/merged",
                "UpperDir": "/var/lib/docker/overlay2/5835436474ae068d546b11a6c9ef078b4717274b331450c1da18613635be809b/diff",
                "WorkDir": "/var/lib/docker/overlay2/5835436474ae068d546b11a6c9ef078b4717274b331450c1da18613635be809b/work"
            },
            "Name": "overlay2"
        },
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:75f1d9657d880da5f75298e8f40e9928bb6e260c50d26f97af196845307e3064",
                "sha256:2497589433b196e119cd5ce52f55e6af38c49f7dc4523cef3497d43a989935ae",
                "sha256:e15f79770c732ebd57dc71a225bbe2f1e7f87f4c1ba5e5caede7f5b8f22c1201",
                "sha256:16c8ac43cfa8535617574113572dbfe57b53d13ca0efe29c12e5ce1bcf5b26cc",
                "sha256:9d5b4891171074a06dd75e6de746d6674cffcd79aea80b27d96f8b373f84720b",
                "sha256:0a0dae3cb6d08ac07be5ddc5b50e911a91b507b16e04de7eff12d80b1882f202",
                "sha256:f913be0497e6083e89eb025dcf3b89cb010378befd3935e0096942e297f26cb9",
                "sha256:93fcd1b9836f63dbb1ce4eb0ac2aa20d72a5ca68cbc3dc5a899cacded2ab5101"
            ]
        },
        "Metadata": {
            "LastTagTime": "0001-01-01T00:00:00Z"
        }
    }
]
</code>
</details>

The output is a large JSON document. The Id is the SHA-256 hash of the image configuration. RepoTags lists the names pointing to it, and RepoDigests holds the digest of the image manifest in the registry, which uniquely identifies the exact content. The Config section holds what the container will do by default. ExposedPorts shows 80/tcp, which is documentation only and does not open the port. Env holds the seven environment variables, such as NGINX_VERSION. Cmd is nginx -g "daemon off;", where daemon off keeps Nginx running in the foreground. This matters because a container lives only as long as its main process lives, and if Nginx moved to the background, the main process would exit and the container would stop at once. The Entrypoint is /docker-entrypoint.sh, which runs the scripts in /docker-entrypoint.d first, and then starts the command. These scripts set up an IPv6 listener, resolve local DNS settings, replace environment variables inside template files, and tune the number of worker processes. The StopSignal is SIGQUIT, which asks Nginx for a graceful shutdown when the container is stopped. The Architecture and Os fields say amd64 and linux, and Size is 69040070 bytes, about 65.8 MiB. The GraphDriver section shows overlay2 together with its directories, and the RootFS section lists eight layers, which matches the eight pull lines and the eight filesystem-creating instructions seen in the history.

Reading such a long JSON is easier with jq. A good first step is to list only the top-level keys.

```bash
docker inspect nginx:alpine | jq '.[0] | keys'
```

```bash
[root@stapp01 docker]# docker inspect nginx:alpine | jq '.[0]  |keys'
[
  "Architecture",
  "Author",
  "Comment",
  "Config",
  "Created",
  "DockerVersion",
  "GraphDriver",
  "Id",
  "Metadata",
  "Os",
  "Parent",
  "RepoDigests",
  "RepoTags",
  "RootFS",
  "Size"
]
```

Here .[0] selects the first element, because docker inspect always returns a list, even for one object. The keys filter prints only the names of the main fields, such as Architecture, Config, GraphDriver, Id, RootFS, and Size. To see every field at every depth as a dotted path, use the longer command.

```bash
docker inspect nginx:alpine | jq '.[0] | paths(scalars) | map(tostring) | join(".")'
```

```bash
[root@stapp01 docker]# docker inspect nginx:alpine | jq '.[0] | paths(scalars) | map(tostring) | join(".")'
"Id"
"RepoTags.0"
"RepoDigests.0"
"Parent"
"Comment"
"Created"
"DockerVersion"
"Author"
"Config.Hostname"
"Config.Domainname"
"Config.User"
"Config.Env.0"
"Config.Env.1"
"Config.Env.2"
"Config.Env.3"
"Config.Env.4"
"Config.Env.5"
"Config.Env.6"
"Config.Cmd.0"
"Config.Cmd.1"
"Config.Cmd.2"
"Config.Image"
"Config.WorkingDir"
"Config.Entrypoint.0"
"Config.Labels.maintainer"
"Config.StopSignal"
"Architecture"
"Os"
"Size"
"GraphDriver.Data.LowerDir"
"GraphDriver.Data.MergedDir"
"GraphDriver.Data.UpperDir"
"GraphDriver.Data.WorkDir"
"GraphDriver.Name"
"RootFS.Type"
"RootFS.Layers.0"
"RootFS.Layers.1"
"RootFS.Layers.2"
"RootFS.Layers.3"
"RootFS.Layers.4"
"RootFS.Layers.5"
"RootFS.Layers.6"
"RootFS.Layers.7"
"Metadata.LastTagTime"


#so we can use this directly with jq
docker inspect nginx:alpine | jq '.[0].Config.Ports'
```

The pipe character passes the output of each step to the next. Step by step, .[0] picks the first object. The paths(scalars) filter produces the path to every leaf value, where a leaf is a final value such as a string or number, and not a nested object or list. A path is a list of keys, for example ["Config","Image"]. The map(tostring) step converts every element of the path to text, which is needed because array positions are numbers, and the join(".") step glues the elements together with dots, giving results like Config.Image or RootFS.Layers.3. The difference between the two commands is that keys shows only the immediate children, and paths(scalars) shows every nested path, which makes it ideal for exploring a large unknown document. The placeholder name imagename in a sample command must be replaced by a real image, otherwise Docker reports that no such object exists.

One subtle behavior should be known. The paths(scalars) filter silently leaves out leaf values that are false or null, because jq treats those as falsy and the internal selection drops them. That is why fields such as Config.AttachStdin or Config.Volumes do not appear in the list above, although they exist in the JSON. An empty string is kept, so Config.User does appear. To include every leaf, use paths(type != "object" and type != "array"). To print values next to their paths, this form works well.

```bash
docker inspect nginx:alpine | jq -r '.[0] | [paths(scalars) as $p | ($p | map(tostring) | join(".")) + " = " + (getpath($p) | tostring)] | .[]'
```

```bash
Id = sha256:15306c4d74667b1bc983f3683fd35331b2eceb1325c860df6905b568b3a0ebbb
RepoTags.0 = nginx:alpine
RepoDigests.0 = nginx@sha256:15306c4d74667b1bc983f3683fd35331b2eceb1325c860df6905b568b3a0ebbb
Comment = buildkit.dockerfile.v0
Created = 2026-12-09T21:18:33.198352844Z
Config.Env.0 = PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
Config.Env.1 = NGINX_VERSION=1.31.11
Config.Env.2 = PKG_RELEASE=1
Config.Env.3 = DYNPKG_RELEASE=1
Config.Env.4 = NJS_VERSION=1.0.2
Config.Env.5 = NJS_RELEASE=1
Config.Env.6 = ACME_VERSION=0.4.2
Config.Entrypoint.0 = /docker-entrypoint.sh
Config.Cmd.0 = nginx
Config.Cmd.1 = -g
Config.Cmd.2 = daemon off;
Config.WorkingDir = /
Config.Labels.maintainer = NGINX Docker Maintainers <docker-maint@nginx.com>
Config.StopSignal = SIGQUIT
Architecture = amd64
Os = linux
Size = 102161978
RootFS.Type = layers
RootFS.Layers.0 = sha256:75f1d9657d880da5f75298e8f40e9928bb6e260c50d26f97af196845307e3064
RootFS.Layers.1 = sha256:2497589433b196e119cd5ce52f55e6af38c49f7dc4523cef3497d43a989935ae
RootFS.Layers.2 = sha256:e15f79770c732ebd57dc71a225bbe2f1e7f87f4c1ba5e5caede7f5b8f22c1201
RootFS.Layers.3 = sha256:16c8ac43cfa8535617574113572dbfe57b53d13ca0efe29c12e5ce1bcf5b26cc
RootFS.Layers.4 = sha256:9d5b4891171074a06dd75e6de746d6674cffcd79aea80b27d96f8b373f84720b
RootFS.Layers.5 = sha256:0a0dae3cb6d08ac07be5ddc5b50e911a91b507b16e04de7eff12d80b1882f202
RootFS.Layers.6 = sha256:f913be0497e6083e89eb025dcf3b89cb010378befd3935e0096942e297f26cb9
RootFS.Layers.7 = sha256:93fcd1b9836f63dbb1ce4eb0ac2aa20d72a5ca68cbc3dc5a899cacded2ab5101
Metadata.LastTagTime = 2026-12-10T03:41:29.142006598Z
Descriptor.mediaType = application/vnd.oci.image.index.v1+json
Descriptor.digest = sha256:15306c4d74667b1bc983f3683fd35331b2eceb1325c860df6905b568b3a0ebbb
Descriptor.size = 10349
Identity.Pull.0.Repository = docker.io/library/nginx
```

For a single field, the built-in Go template format is faster, as in docker inspect --format '{{.Config.Env}}' nginx:alpine. When a name could belong to an image or a container, adding --type image removes the ambiguity.

**How Docker Starts and What Moby Means**

The Docker daemon is started by systemd with a command like the following.

```bash
/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

The program dockerd is the Docker daemon. The -H flag tells it where to listen for client requests, and fd:// means it should use the socket handed over by systemd, which is the file /var/run/docker.sock created by the docker.socket unit. This is why the docker command works only for users who can access that socket. The --containerd option points dockerd to the already running containerd service instead of starting its own copy.

This shows that Docker is built from layers, each doing one job. The docker command is only a client, and it sends REST requests through the socket to dockerd. The daemon handles images, networks, volumes, and the API, but it hands the actual running of containers to containerd. Containerd manages the container lifecycle and image content, and it starts a small helper process called containerd-shim-runc-v2 for each container. That shim calls runc, the low-level tool that creates the isolation using Linux namespaces and cgroups and then starts the container's main process. Namespaces give the container its own view of processes, network, and filesystem, and cgroups limit the resources it can use. After the process starts, runc exits and the shim stays as the parent, so containers keep running even if dockerd or containerd is restarted.

Moby is the name of the open-source project behind Docker Engine. In 2017 Docker moved its upstream source code, which was in the repository docker/docker, to a project called Moby, named after Docker's whale mascot. The idea was to separate the open-source components from the commercial Docker product, much like Fedora and Red Hat Enterprise Linux. Docker Engine is built from Moby's code, together with other parts such as containerd and runc. The name also appears inside the system. Containerd organizes its data in namespaces, and Docker uses the namespace moby for all its containers, which is why the runtime directory contains a folder called moby. Kubernetes uses the namespace k8s.io, so the containers of different tools stay separate even inside one containerd. The command ctr -n moby containers ls shows Docker's containers from containerd's point of view.

**Where Docker Keeps Its Data**

Docker stores everything in one root directory, which can be found like this.

```bash
docker info | grep "Docker Root Dir"
```

```bash
[root@stapp02 ~]# docker info | grep -iE "storage drive|root dir"
 Storage Driver: overlay2
 Docker Root Dir: /var/lib/docker
```

The default is /var/lib/docker, and it can be moved with the data-root setting in /etc/docker/daemon.json, which is common when /var is small. Its contents are as follows. The directory buildkit holds the cache and metadata of BuildKit, the engine that runs docker build. The directory containers holds one folder for each container, named by the container ID. The file engine-id holds a unique identifier of this Docker installation. The directory image holds the image database for the storage driver, and its parts are described below. The directory network holds network state such as the bridge networks. The directory overlay2 holds the real file contents of the image layers and the containers. The directory plugins is for Docker plugins, runtimes is for additional container runtimes, swarm holds Docker Swarm state, tmp is a scratch area used during pulls and builds, and volumes holds the data of named volumes, each in a folder with a _data subdirectory.

Inside image/overlay2 there are four items. The file repositories.json maps each name and tag to an image ID. The folder imagedb holds the image configurations, where the file under content/sha256 named after the image ID is the very JSON that docker inspect shows, and metadata holds small extra details such as the last update time. The folder layerdb describes the layers. For every layer it records the identifier of its overlay2 folder in a file named cache-id, the layer's diff ID, its size, and its parent, and under mounts it keeps the same information for each container's writable layer. The folder distribution keeps the mapping between the compressed layer digests used by registries and the uncompressed diff IDs used locally, so that Docker can reuse layers when pushing and pulling.

Each container folder under containers holds config.v2.json, which stores the container's settings and state, hostconfig.json, which stores host-level settings such as port mappings, restart policy, and resource limits, and the files hostname, hosts, and resolv.conf, which are given to the container. It also holds a log file named after the container ID ending in -json.log, which stores everything the container writes to standard output and error, because the default logging driver is json-file. These logs can grow without limit, so on busy systems log-opts such as max-size and max-file should be set. The mounts folder holds mount points, and checkpoints is used by the checkpoint feature.

A very useful habit is to check the timestamps. The command ls -larth lists all items in long format, with sizes in human-readable form, sorted by time, and the reverse option shows the oldest first. In the lab, the top-level folders carry the time at which the Docker service first started, and only tmp, overlay2, and containers show a later time, which is exactly the time the first image was pulled and the first container was run. The same comparison shows the link counts. Before any pull, overlay2 had a link count of 3, meaning it held only its small l folder. After the pull and run it had a link count of 13, meaning eleven subfolders. The containers folder changed from 2 to 3, meaning one container folder had appeared. Note that the command ll is only an alias that some distributions provide, which is why it reported command not found, and ls -l always works.

**Storage Drivers**

An image is made of stacked read-only layers, and a running container adds one writable layer on top. The storage driver is the part of Docker that stores these layers on disk and presents them to the container as one single filesystem. The command below shows which one is in use.

```bash
docker info | grep -iE "storage drive|root dir"
```

```bash
[root@stapp02 ~]# docker info | grep -iE "storage drive|root dir"
 Storage Driver: overlay2
 Docker Root Dir: /var/lib/docker
```

The result Storage Driver: overlay2 is the modern default on Linux. It is built on OverlayFS, a union filesystem in the Linux kernel, which can merge several directories into one view. OverlayFS has four parts. The lowerdir is a stack of read-only layers, here the image layers. The upperdir is the writable layer where changes go. The workdir is a scratch folder that the kernel needs for its own work, and the merged directory is the unified view that the container sees as its root filesystem. This works through copy-on-write. Reading a file simply reads it from the layer where it lives, while changing a file first copies it up into the writable layer, and the change happens there, so the original layer stays untouched. Deleting a file from a lower layer is recorded by a special marker called a whiteout in the upper layer. Because layers are shared, ten containers from the same image use the image layers once, and each adds only its own small writable layer. This is why containers start quickly and use little disk space.

The driver can differ between machines because Docker chooses it according to the kernel, the backing filesystem, and the settings. Common drivers are overlay2, which is the default on any modern kernel and works on XFS with the d_type option or ext4, fuse-overlayfs, used for rootless setups, btrfs and zfs, which use features of those filesystems, devicemapper, which was the default on RHEL and CentOS 7 and is now deprecated, aufs, an old driver of earlier Ubuntu versions, and vfs, which copies everything and is used only for testing. A driver can be forced with the storage-driver setting in /etc/docker/daemon.json, and changing it makes the existing images and containers invisible, so it should be done only on a fresh installation.

Another source of confusion is the names overlay2 and overlayfs. They are not different technologies, because both use the same kernel feature, OverlayFS. The name overlay2 belongs to Docker's classic graph driver, which stores layers under /var/lib/docker/overlay2. The name overlayfs belongs to containerd's snapshotter, which is the component that prepares filesystems for containers inside containerd. Newer Docker releases can use the containerd image store, particularly on fresh installations, and in that mode docker info shows overlayfs together with a driver type of io.containerd.snapshotter.v1, and the layers live under /var/lib/containerd instead of /var/lib/docker/overlay2. So seeing one name on one server and the other name on another usually means that they use different Docker versions or image stores. The name overlayrootfs does not exist as a driver.

**What Happens When an Image Is Pulled and a Container Is Run**

A comparison of the same server before and after the first docker run shows the changes clearly. Before anything is pulled, docker ps is empty. The file repositories.json holds only {"Repositories":{}}, and the folders imagedb/content, imagedb/metadata, layerdb, and distribution are empty. After the command docker run -d --name nginx_2 nginx:alpine, the following sequence takes place.

The client sends the request through the Docker socket to dockerd, which checks its local image records, finds nothing, and prints Unable to find image locally. It then contacts the registry, which is Docker Hub, receives a manifest list describing the image for every platform, and selects the manifest for linux/amd64. It then downloads the image configuration and the layers, which are compressed archives, in parallel. In the output there are eight lines saying Pull complete, one per layer, each identified by the digest of the compressed layer. Each layer is verified against its digest, unpacked into its own folder under /var/lib/docker/overlay2, and recorded in layerdb. The image configuration is written to imagedb/content/sha256, and repositories.json is updated. It then lists the tag nginx:alpine and also the digest form, both pointing to the same image ID, and that is why the file grows from 19 bytes to 271. The messages Digest and Status: Downloaded newer image end the pull.

Next, the container is created. Docker creates a folder for it under /var/lib/docker/containers, adds a writable layer in overlay2 along with a companion folder ending in -init, mounts everything as one merged filesystem, and prepares the network by connecting the container to the default docker0 bridge with its own IP address. The init layer is a small read-only layer that holds files Docker injects into every container, such as hosts and resolv.conf, so they never become part of an image. In the lab the overlay2 folder afterwards contained eight image layer folders, one container layer folder with its -init partner, and the l folder, which is eleven entries in total. The l folder holds short symbolic links to the layers, so that the mount command stays under the kernel's length limit for mount options. Finally, dockerd asks containerd to start the task. Containerd starts a shim, the shim calls runc, and runc creates the namespaces and cgroups, switches the root to the merged directory, and runs the entrypoint. The runtime's working folder for this container appears as /var/lib/containerd/io.containerd.runtime.v2.task/moby/followed by the container ID.

**The Container's Writable Layer**

Anything a running container changes lands in its writable layer. This can be viewed with docker diff.

```bash
docker diff nginx_1
```

```bash
[root@stapp01 docker]# docker diff nginx_1
C /etc
C /etc/nginx
C /etc/nginx/conf.d
C /etc/nginx/conf.d/default.conf
C /var
C /var/cache
C /var/cache/nginx
A /var/cache/nginx/client_temp
A /var/cache/nginx/fastcgi_temp
A /var/cache/nginx/proxy_temp
A /var/cache/nginx/scgi_temp
A /var/cache/nginx/uwsgi_temp
C /run
A /run/nginx.pid
```

The letters at the start of each line mean A for added, C for changed, and D for deleted. For the Nginx container the output shows that /etc/nginx/conf.d/default.conf was changed, which is the entrypoint script adding an IPv6 listener, that several temporary folders under /var/cache/nginx were added, and that /run/nginx.pid was added when Nginx started. The parent folders are marked as changed because their contents changed. Everything else in the container is identical to the image, which is why the layer is small.

The size of that layer is shown by docker ps -s.

```bash
docker ps -s
```

```bash
[root@stapp01 docker]# docker ps -s
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS     NAMES     SIZE
531061e7f70b   nginx:alpine   "/docker-entrypoint.…"   45 minutes ago   Up 45 minutes   80/tcp    nginx_1   1.09kB (virtual 69MB)
```

The SIZE column reads 1.09kB (virtual 69MB). The first number is only the container's own writable layer, and the number in brackets is the size of the image underneath, which is shared by all containers of that image. The log file is not counted, because it lives outside the layers. The merged view of a container can be located with docker inspect nginx_1 --format '{{.GraphDriver.Data.MergedDir}}', and as root, the container's files can be browsed at that path from the host. It must be used only for reading, because changing files there bypasses Docker.

**The Containerd and Podman Directories**

The folder /var/lib/containerd is the root of containerd itself, separate from Docker's. The names of its subfolders are the names of containerd plugins. The folder io.containerd.content.v1.content is the content store, where raw blobs are kept under blobs/sha256. In the lab it held only two small files after the pull, one of 10,349 bytes that matches the digest of the pulled image, which is most likely the multi-platform manifest list, and one of 2,497 bytes that is most likely the manifest of the Linux amd64 image. The layers themselves were not there, because the classic Docker image store keeps them in /var/lib/docker. The folder io.containerd.metadata.v1.bolt holds containerd's metadata database. The folders io.containerd.snapshotter.v1.overlayfs and io.containerd.snapshotter.v1.native hold the snapshots that containerd prepares for filesystems, with the first using OverlayFS and the second using plain copying. The folder io.containerd.runtime.v1.linux belongs to the old runtime and is mostly unused, and io.containerd.runtime.v2.task is the working area of the current runtime, containing one folder per namespace and then per container. The folder tmpmounts is for temporary mount points.

On some servers there is also a folder /var/lib/containers. This belongs to Podman, Buildah, and CRI-O, which share a common storage library, and its main data sits under /var/lib/containers/storage. Rootless users of these tools have the same data under ~/.local/share/containers/storage. It appears mostly on Red Hat family systems, where Podman is often installed by default. Other folders next to these, such as kubelet, k0s, and rancher, belong to Kubernetes, and these distributions keep their own container data.

**Extra Practical Points Worth Remembering**

The first point is that the PORTS column showing 80/tcp does not mean the port is reachable from outside. It only shows the port declared by the image. To reach Nginx from another machine, the port must be published with the -p flag, as in docker run -d -p 8080:80 --name nginx_1 nginx:alpine, which maps port 8080 on the host to port 80 in the container. On the host itself, the container can be tested through its own IP, found with docker inspect -f '{{.NetworkSettings.IPAddress}}' nginx_1, and then curl against that address.

The second point is about tags. The alpine tag is a moving label, and the image used here was built only a few hours before it was pulled, so the same tag pulled a week later can give different content. For repeatable results, pin a specific version, such as nginx:1.30.9-alpine, or even a digest, such as nginx@sha256:15306c4d..., which can never change. The digest is shown in RepoDigests of docker inspect.

The third point is the set of everyday commands for a running container. The command docker logs nginx_1 shows the output, which works because Nginx's log files are linked to standard output and error. The command docker exec -it nginx_1 sh opens a shell inside it, and since Alpine has no bash, sh is the right shell. The command docker top nginx_1 shows its processes, and docker stop nginx_1 sends SIGQUIT, the image's stop signal, and force-kills after ten seconds if it does not exit. The host can also see the container's processes. The PID from docker inspect -f '{{.State.Pid}}' nginx_1 is the host's number of the Nginx master process, and the folder /proc/<PID>/ns shows the namespaces that isolate it.

The fourth point is restart behavior. Without a restart policy, the container stays stopped after a reboot or a crash. Adding --restart unless-stopped to the run command brings it back automatically, which is useful when the requirement is to keep it running.

The fifth point is disk usage. Images, containers, and volumes accumulate under /var/lib/docker, and docker system df shows how much space each type uses, while docker system prune removes unused data. This should be used carefully on servers, because it deletes stopped containers and unused images.

The sixth point is that the original notes say docker ps stands for process status, and that is correct, but it is worth adding that Docker uses the Linux ps naming style on purpose, so docker ps -a, docker rm, and docker rmi feel familiar to Linux administrators. Another small correction is to the search note, which should be read as follows. The command docker search finds repositories from Docker Hub only, and for tags it cannot be used. An alternative that needs no Docker is the tool skopeo, with skopeo list-tags docker://docker.io/library/nginx, which lists the tags of any registry directly.
