# Server

Starting the server takes two lines.

`main.swift`
```swift
import Vapor

let server = Server()
server.run()
```

You can also choose which port the server runs on.

```swift
server.run(port: 8080)
```

If you are having trouble connecting, make sure your ports are open. Check out `apt-get ufw` for simple port management.

## Router

The `router` property may be set on the `Server` at any time while the server is running. The `router` property can be set to any class that conforms to the `RouterDriver` protocol. Visit [Routing](Routing) to learn more.

## Middleware

The `middleware` array on the `Server` can contain an unlimited amount of classes conforming to the `Middleware` protocol. Requests and their corresponding responses will be passed through each item in the `middleware` array before the response is written back to the client. Visit [Middleware](Middleware) to learn more.

## ServerDriver

By default, Vapor uses the included `SocketServer` class to parse requests and write responses. However, any class that conforms to the `ServerDriver` protocol may be used as the server driver. Simply initialize the `Server` with the desired driver.

```swift
let server = Server(driver: myServerDriver)
```

To be a `ServerDriver`, the class must be bootable to a given port, haltable, and must delegate its received events back to the `ServerDriverDelegate`.

```swift
public protocol ServerDriver {
    func boot(port port: Int) throws
    func halt()
    
    var delegate: ServerDriverDelegate? { get set }
}
```

The `ServerDriverDelegate` will automatically be set to the single instance of `Server` you create in your application.

```swift
public protocol ServerDriverDelegate {
    func serverDriverDidReceiveRequest(request: Request) -> Response
}
```