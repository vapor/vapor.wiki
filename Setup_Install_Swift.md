# Install Swift

Swift 2.2 or later will need to be installed on the server to compile and run Vapor.

## Swift 2.2 or 3?

If you are simply trying Vapor out, you should use Swift 3.0 since it includes the Swift Package Manager and will be the easiest to use. But, if you want to use Vapor in a more stable environment, opt for Swift 2.2 which is officially supported by Apple.

## Install

### Mac

Swift 2.2 is installed with the latest version of Xcode (7.3). But, if you want to install 3.0 or on any version of Linux, you will need to download it from Swift.org.

### Download

Head over to the [Swift Download](https://swift.org/download/) page and download the Latest Development (3.0) or Release (2.2) Snapshot for your Ubuntu or OS X version. Copy the link and download the `.tar.gz` to your server with the following command.

```shell
cd ~ # home directory
wget https://swift.org/builds/<VERSION>/swift-<VERSION>/swift-<VERSION>.tar.gz
```

## Prepare

Unzip the downloaded file by running the following command.

```shell
tar -zxvf swift-<VERSION>.tar.gz
mv swift-<VERSION>.tar.gz swift
```

## Path

Add the `swift` executable to your `PATH`

### Mac

```shell
vim ~/.bash_profile
export PATH=/Users/<USERNAME>/swift/usr/bin/:"{$PATH}"
source ~/.bash_profile
```

### Ubuntu

```shell
vim ~/.bashrc
export PATH=/home/<USERNAME>/swift/usr/bin/:"{$PATH}"
source ~/.bashrc
```

## Dependencies

### Ubuntu

Install Swift's dependencies.

```shell
sudo apt-get update
sudo apt-get install clang libicu-dev
```

## Verify

```shell
swift --version
```

Should output something like:

### Swift 2.2

```shell
Apple Swift version 2.2 (swiftlang-703.0.18.1 clang-703.0.29)
Target: x86_64-apple-macosx10.9
```

### Swift 3.0

```shell
Swift version 3.0-dev (LLVM a7663bb722, Clang 4ca3c7fa28, Swift 1c2f40e246)
Target: x86_64-unknown-linux-gnu
```

[Vapor with Swift 2.2 &rarr;](Setup_Swift_2)

[Vapor with Swift 3.0 &rarr;](Setup_Swift_3)