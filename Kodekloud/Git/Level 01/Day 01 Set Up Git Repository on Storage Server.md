**Git Day 1: Creating a Central Bare Repository**

Git is a distributed version control system, which means every developer keeps a complete copy of a project's history on their own machine. Even so, a team still needs one shared place where everyone's work comes together. This task was to set up that shared place on a server, in the form of a central repository that a whole development team can use to collaborate on a project. It also introduces one of the most important ideas in Git, the difference between a regular working repository and a bare repository.

**The Task**

On the designated Storage Server, two things had to be done. First, install the git software package. Second, create a new bare Git repository at the location /opt/cluster.git.

**The Solution**

After connecting to the server over SSH, the work needs only two main commands. The first installs Git.

```bash
sudo yum install -y git
```

Here yum is the package manager of Red Hat style Linux systems, and it downloads and installs software together with its dependencies. The -y option answers yes automatically to the confirmation prompts, and sudo runs the command with administrator rights, because installing software changes the whole system.

The second command creates the repository, and the --bare option in it is the key part of the task.

```bash
sudo git init --bare /opt/cluster.git
```

The git init command normally turns a folder into a repository. With --bare, Git creates the repository without any working directory, so the folder contains only Git's internal data. The path /opt/cluster.git is where it is created, and sudo is needed here because the /opt directory is owned by root, so a normal user is not allowed to create folders inside it. The .git ending in the folder name is only a naming convention, but a very common one, since it makes bare repositories easy to recognize.

To confirm that it worked, list the contents of the new directory.

```bash
ls -l /opt/cluster.git
```

The output shows items such as HEAD, config, description, hooks, info, objects, and refs. This is exactly what a bare repository looks like. Notice that no project files appear, because a bare repository stores only Git's tracking data. The objects folder holds all the content of the project in compressed form, refs holds the branches and tags, HEAD says which branch is the default one, config holds the repository settings, and hooks holds optional scripts that run on certain events.

**A Problem Faced Before Connecting: SSH Login Refused**

Before any of these commands could run, the first attempt to log in to the Storage Server with ssh failed with this message: System is booting up. Unprivileged users are not permitted to log in yet. Please come back later.

This was not a mistake in the command or the password. The server was still in the middle of starting up. During boot, Linux creates a file called /run/nologin, and while that file exists, only the root user can log in. Once all the essential services are running, the system removes it automatically. This is a safety measure, because letting ordinary users in while the system is half ready could cause unpredictable behavior. The fix was simply to wait about thirty to sixty seconds and run the same ssh command again, after which the login worked normally. On a freshly started lab or cloud server, this message is common, and it should be read as a sign that the machine needs a little more time.

**Why a Central Repository Is Needed**

In a team, every developer works on their own copy of the code on their own machine. To share their work and receive the work of others, they need a common meeting point. The bare repository on the server is that meeting point, and it acts as the single source of truth for the project. Developers clone the repository to their machines, make changes, and push the new commits back to this central location. Cloning means making a full copy of a repository, and pushing means sending your new commits to another repository. The same flow works in the other direction, where teammates pull the latest changes from the central copy. This is the basic workflow of collaborative development, and it is the same thing that GitHub, GitLab, and Bitbucket do on a large scale. In other words, the repository created on this server is a small private version of those services.

**Bare Versus Working Repositories**

This is the most important concept of the day. A working repository, which can also be called a normal repository, is what you get when you run git init inside a project folder on your own computer. It contains two parts. The first is the working directory, which holds the actual project files that you can see and edit, such as index.html or app.js. The second is the hidden .git directory, which contains Git's complete history, commits, branches, and tracking information.

A bare repository contains only what would normally be inside the .git directory. There is no working directory, so you cannot go into it and see the project files. Its only job is to receive and send Git data when developers push and pull. A good way to picture it is a library warehouse compared with a reading desk. A working repository is the reading desk, where books are opened and edited. A bare repository is the warehouse shelf, where books are only stored and handed out, and nobody sits there to write in them.

The reason it must be bare is that a central repository should never be edited directly. If it had a working directory, someone could change files right on the server, and those changes would not be tracked as proper commits. That would cause conflicts when developers later try to push their own work. A bare repository enforces the rule that every change must arrive through a proper git push. There is also a deeper technical reason, which is covered in the extra points below.

**Command Reference**

The command sudo yum install -y git installs Git, where yum is the package manager, -y accepts the prompts automatically, and git is the package name. The command sudo git init --bare /opt/cluster.git initializes a repository, where git init is the command that creates it, --bare tells Git not to create a working directory, which suits a central server, and /opt/cluster.git is the location on the server's filesystem.

**Extra Practical Points Worth Remembering**

The first and most important point is file ownership. Because the repository was created with sudo, everything inside it is owned by root. When developers later try to push over SSH, they connect as their own users, who have no permission to write into a root-owned folder, so the push fails with a permission denied error. This is the most common problem in real setups. There are two clean ways to avoid it. One is to create the repository as a dedicated user, commonly named git, and let every developer connect as that user. The other is to share it through a Linux group, by creating a group for developers, giving the repository to that group with chgrp, and initializing it with the shared option.

```bash
sudo git init --bare --shared=group /opt/cluster.git
sudo chgrp -R developers /opt/cluster.git
```

The shared option sets the right permissions and the setgid bit, which makes every new file inside the repository automatically belong to the same group, so that files created by one developer remain writable by the others.

The second point is the real reason a central repository must be bare. By default, Git refuses a push to the branch that is currently checked out in a non-bare repository. The setting behind this is receive.denyCurrentBranch. The reason is that such a push would change the repository's history underneath the files in its working directory, leaving the two out of sync and risking the loss of uncommitted work. So the problem with a non-bare central repository is not only that people could edit files by hand, it is that normal pushes would not even work. A bare repository has no checked-out branch, so this problem disappears completely.

The third point is that the bare status can be verified, not only guessed from the directory contents.

```bash
git -C /opt/cluster.git rev-parse --is-bare-repository
git -C /opt/cluster.git config core.bare
```

Both commands should print true. The -C option tells Git to act as if it was run inside that folder.

The fourth point is the default branch name. A repository created by an older Git, such as the one in older Red Hat based distributions, uses master as the default branch, while modern practice uses main. Newer Git versions, from 2.28 onwards, allow choosing it at creation time.

```bash
sudo git init --bare --initial-branch=main /opt/cluster.git
```

On older versions that lack this option, the same result is achieved by changing HEAD directly.

```bash
sudo git --git-dir=/opt/cluster.git symbolic-ref HEAD refs/heads/main
```

It is better to decide this in the beginning, because if the server says master while the developers' local branches say main, the first clone and push can behave in a confusing way.

The fifth point is how developers actually use the new repository. From their own machines, they clone it over SSH.

```bash
git clone user@storage-server:/opt/cluster.git
```

Because the repository is brand new and has no commits, Git will warn that it is cloning an empty repository, which is expected. After making the first commit locally, the first push has to name the branch, for example git push origin main, and from then on the repository holds the project. The same repository can also be added to an existing local project as a remote with git remote add origin followed by the same address.

The sixth point is a safety check that appears in newer Git versions. Since Git 2.35.2, Git refuses to work in a repository owned by a different user than the one running the command, and it reports an error about dubious ownership. This protects against malicious repositories placed by other users. The fix on a trusted shared server is either to correct the ownership properly, as in the first point, or to mark the folder as safe with git config --global --add safe.directory followed by the path.

The seventh point is that the hooks folder inside a bare repository is very useful later. Hooks are small scripts that Git runs automatically when something happens. A post-receive hook, for example, runs right after a push is accepted, and teams use it to deploy the latest code, send notifications, or start automated builds. This is one more reason the bare repository on a server is more than a simple storage folder.

The eighth point is about security on shared servers. If developers only need to push and pull, they do not need a full login shell on the server. Setting the shell of the git user to git-shell restricts the account to Git operations only, so that a developer cannot run arbitrary commands on the machine. Finally, on newer systems yum is only a compatibility name for dnf, so both commands do the same installation, and since this server is the single source of truth, it is wise to back up /opt/cluster.git regularly, for example with a simple scheduled copy, because losing it means losing the shared history, apart from whatever copies exist on developers' machines.
