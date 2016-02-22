# Server

Starting the server takes two lines.

`main.swift`
```swift
import Vapor

let app = Application()
app.start()
```

You can also choose which port the server runs on.

```swift
app.start(port: 8080)
```

If you are having trouble connecting, make sure your ports are open. Check out `apt-get ufw` for simple port management.

## RouterDriver

The `router` property may be set on the `Application` at any time while the server is running. The `router` property can be set to any class that conforms to the `RouterDriver` protocol. Visit [Routing](Routing) to learn more.

```swift
app.router = Foo.Router()
```

Visit [Drivers](Driver) to learn more.

## Middleware

The `middleware` array on the `Application` can contain an unlimited amount of classes conforming to the `Middleware` protocol. Requests and their corresponding responses will be passed through each item in the `middleware` array before the response is written back to the client. Visit [Middleware](Middleware) to learn more.

## Providers

The `providers` array on the `Application` can be used to add functionality to your application. Visit [Providers](Provider) to learn more.

## ServerDriver

By default, Vapor uses the included `SocketServer` class to parse requests and write responses. However, any class that conforms to the `ServerDriver` protocol may be used as the server driver. Simply set the `server` property with the desired driver.

```swift
app.server = Bar.Server()
```

Visit [Drivers](Driver) to learn more.