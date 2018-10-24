This guide will walk you through I.A.'s installation process. After this guide, you should have an instance running with a simple local identity provider.

To follow this guide, you will need to have basic knowledge of shell.

## Prerequisites

First, make sure you meet the system requirements.

* A UNIX based operating system (macOS or Linux)
* Node.js 8.x.
* A MongoDB installation, it **cannot be protected by a password.**
* A Redis installation, it **cannot be protected by a password.**
* Git CLI must be installed.

> Latest stable version of MongoDB and Redis are recommended, older version may work, however it is not guaranteed.

## Clone Repository

You need to clone the repository.

```shell
$ git clone https://github.com/junthehacker/Identity-Atheneum.git
```

This will clone the latest version of I.A.

## Install Dependencies

After cloning the repository, cd into the source folder.

```shell
$ cd Identity-Atheneum
```

Run npm install to install all dependencies.

```shell
$ npm install
```

## Run Build

Identity Atheneum must be built before you can run it, I have included a convenient script for you to use called `build.sh`.

```shell
$ ./build.sh
```

You should see something like the following as output:

```shell
Wed 24 Oct 2018 13:27:07 EDT Begin build...
Wed 24 Oct 2018 13:27:07 EDT Transpiling JavaScript...
Wed 24 Oct 2018 13:27:08 EDT JavaScript Transpiled.
Wed 24 Oct 2018 13:27:08 EDT Copying views...
Wed 24 Oct 2018 13:27:08 EDT Views copied.
Wed 24 Oct 2018 13:27:08 EDT Building static assets...
Wed 24 Oct 2018 13:27:09 EDT Static assets built.
```

If it fails to build, please follow [Manually Build](#) to manually build the system.