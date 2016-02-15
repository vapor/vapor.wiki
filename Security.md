# Security

## SSL

Coming soon with OpenSSL.

## Hash

Vapor currently supports `SHA1` hashes. 

```swift
let hello = Hash.make("world")
```

For added security, set a custom `applicationKey` on the `Hash` class.

```swift
Hash.applicationKey = "my-secret-key"
```