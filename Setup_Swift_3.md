# Vapor with Swift 3.0

The easiest way to get started using Vapor with Swift 3.0 is to clone the example repository.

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
swift build
```

## Manual

If you want, you can create your project from scratch.

### Folder Structure

```shell
swift build --init
```

This command will create the basic structure for our app.

```
.
├── Package.swift
├── Sources
│   └── main.swift
└── Tests
```

### Extra Folders

Vapor uses a `Resources` and `Public` folder at the root directory of the project. Create those folders as well.

```shell
mkdir Resources
mkdir Public
```

### Dependencies

Include Vapor as a dependency to your package.

```
import PackageDescription

let package = Package(
    name: "VaporApp",
    dependencies: [
        .Package(url: "https://github.com/qutheory/vapor.git", majorVersion: 0)
    ],
    exclude: [
        "Public",
        "Resources",
		"Tests",
    ]
)
```

### Compile

You are ready to compile and run.

```shell
swift build
```

[Advanced Setup &rarr;](Setup_Advanced)