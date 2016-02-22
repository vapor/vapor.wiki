# Getting Started

To use Vapor, add the dependency to your `Package.swift` file and then `import Vapor`.

```swift
let package = Package(
    name: "MyApp",
    dependencies: [
        .Package(url: "https://github.com/qutheory/vapor.git", majorVersion: 0),
    ]
)
```

Or, if you are starting a new project, fork and clone [Vapor Example](https://github.com/qutheory/vapor-example). Check out the [live demo](http://vapor.qutheory.io) of the example running on Ubuntu.

You can also download the alpha [Vapor Installer](https://github.com/mpclarkson/vapor-installer), which allows you to create a new project at the command line e.g. `vapor new MyProject`

# Installation

If this is your first time working with Swift on Linux, you will need to install Swift 2.2 or later. This is a complete guide to getting Vapor to compile and run. It is specifically for Ubuntu 14.04 on DigitalOcean, though it should be helpful for any Linux server.

## Create Server

Create your Linux server. This guide was created using a Micro Ubuntu 14.04 LTS Droplet on DigitalOcean in the NYC 3 region.

### Setup SSH

Make sure you can SSH into your server as a non-root user with sudo privelege. For help setting this up, check out DigitalOcean's [Initial Server Setup with Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04) guide.

## Install Swift

Swift 2.2 or later will need to be installed on the server to compile and run Vapor.

### Download

Head over to the [Swift Download](https://swift.org/download/) page and download the Latest Development Snapshot for your Ubuntu version. Copy the link and download the `.tar.gz` to your server with the following command.

```shell
cd ~
wget https://swift.org/builds/development/ubuntu1404/swift-DEVELOPMENT-SNAPSHOT-<VERSION>/swift-DEVELOPMENT-SNAPSHOT-<VERSION>-ubuntu-1404.tar.gz
```

### Swift

Unzip the downloaded file by running the following command.

```shell
tar zxvf swift-DEVELOPMENT-SNAPSHOT-<VERSION>.tar.gz
mv swift-DEVELOPMENT-SNAPSHOT-<VERSION>-ubuntu-1404.tar.gz swift
```

### Path

Add the `swift` executable to your `PATH`

```shell
vim ~/.bashrc
export PATH=/home/<USERNAME>/swift/usr/bin/:"{$PATH}"
```

### Dependencies

Install Swift's dependencies.

```shell
sudo apt-get update
sudo apt-get install clang libicu-dev
```

### Verify

```shell
swift --version
```

Should output something like:

```shell
Swift version 3.0-dev (LLVM a7663bb722, Clang 4ca3c7fa28, Swift 1c2f40e246)
Target: x86_64-unknown-linux-gnu
```

## Clone Example

Clone your fork of the Vapor Example.

```shell
sudo apt-get install git
git clone git@github.com:qutheory/vapor-example.git
```

### Compile

Compile the application into an executable.

```shell
cd vapor-example
swift build --configuration release
```

## Automatic Startup

To automatically start your web app when the server boots, add the following file to your init directory.

`/etc/init/vapor-example.conf `

```conf
description "Vapor Example"

start on startup

exec /home/<USERNAME>/vapor-example/.build/release/VaporApp --port=80 --workDir=/home/<USERNAME>/vapor-example
```

Now you can run the following command to boot your server in the background

```shell
sudo start vapor-example
```

The following script may be useful for updates.

```shell
git pull
swift build --configuration release
sudo stop vapor-example
sudo start vapor-example
```

### Ports

Checkout `ufw` for help opening ports for your Vapor app to connect to.

```shell
sudo apt-get install ufw
```

# Heroku

To deploy on Heroku, one can use [Kyle Fuller's Heroku buildpack](https://github.com/kylef/heroku-buildpack-swift) which works out of the box with the `vapor-example`.