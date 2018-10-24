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

## Basic Configuration

You must have a basic configuration file before you can do anything else. The primary configuration file for I.A. is called `config.yml` and is located at the root of the repository.

Modify this file so it look like the following (replace the fields of course):

```yaml
port: 3000 # Port you wish to run on
host_root: http://localhost:3000 # Make sure you don't include / at the end
redis:
  host: localhost # Your redis host
  port: 6379 # Your redis port
mongo:
  url: mongodb://localhost:27017/ia # Your MongoDB connection URL, make sure you have /dbname at the end
app_secret: my_secret # Random string, used to encrypt sessions
master_key: localmaster # Master API key, make sure it is long and hard to guess

identity_providers:
  - type: local # We define the IdP type as local
    name: local_provider # We call it local_provider, name can only contain lowercase letters and underscores
    display_name: Local Identity Provider # The display name on login page
```

You can now start the server, by running the following command:

```shell
$ node ./lib
```

If everything goes well, you should see `Configuration validated.`

At this point, since it is your first run, the system will ask you to create an admin account, just follow the prompt and make sure you keep note of your admin password.

You should see following output once the setup is complete.

```
========================================
 ___      ________
|\  \    |\   __  \
\ \  \   \ \  \|\  \
 \ \  \   \ \   __  \
  \ \  \ __\ \  \ \  \ ___    Build 59
   \ \__\\__\ \__\ \__\\__\   0.2
    \|__\|__|\|__|\|__\|__|   Dandelion
```

You now have a fully working I.A. installation.

You might wish to proceed to [Validate Your Installation](Validate-Installation).