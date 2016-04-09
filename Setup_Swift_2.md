# Vapor with Swift 2.2

Get started using Vapor with Swift 2.2 using the Vapor Command Line Interface (CLI).

## Vapor CLI

Install the Vapor CLI.

### Homebrew

If you're on a Mac and you have [Homebrew](https://brew.sh/) installed, you can install the Vapor CLI easily.

```shell
brew tap qutheory/tap
brew install vapor-swift-2
```

### Manual / Ubuntu

If you're on Ubuntu, or want to install without Homebrew, simply paste the following snippet into your shell.

```shell
git clone https://github.com/qutheory/vapor
cd vapor
git checkout swift-2-2
sudo make install
```

#### Build Manually

If you see an error like the following, then you're trying to run Vapor on an unsupported architecture and you will need to build it manually.

```shell
make: *** No rule to make target `Release/0.3.3_Linux_x86_64/libVapor.so', needed by `install'.  Stop.
```

Run the following command to compile Vapor from the source code. 

```shell
make release
```

If it works, run the install script again to install Vapor.

```shell
sudo make install
```

You can now cleanup.

```shell
cd ..
rm -rf vapor
```

### Test Installation

List the available commands of the `vapor` CLI.

```shell
vapor help
```

## Create Project

Creating a new project clones the Vapor Example.

```shell
vapor new my-project
cd my-project
vapor build --swift2.2
vapor run --swift2.2
```

## More Information

Whether you install with Homebrew or manually, the installation process will add the Vapor CLI to your `bin` as well as add all of Vapor's shared libraries to your `lib` and `include` folders. 

This will allow you to link Vapor into your applications using `-lVapor`

[Advanced Setup &rarr;](Setup_Advanced)