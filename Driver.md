# Drivers

Drivers are what makes Vapor such a modular and portable framework. Drivers embrace protocol-oriented programming, what Apple is positioning as the successor to object-oriented programming. Learn more about protocol-oriented programming by watching Apple's WWDC Keynote [Protocol-Oriented Programming in Swift](https://developer.apple.com/videos/play/wwdc2015-408/).

Everything in Vapor is protocol based. From the Server, to the Router, to the View renderers. What does this mean? It means that every piece of Vapor can be easily swapped out for another piece that can fulfill the same function, but in a different way. This means that if you are using Vapor, you are not tied to a any single implementation. 

To best understand Drivers, let's see one in action.

## ServerDriver

The `SocketServer` included in Vapor conforms to the `ServerDriver` protocol. 

```swift
public protocol ServerDriver {
    func boot(port port: Int) throws
    func halt()
    
    var delegate: ServerDriverDelegate? { get set }
}

public protocol ServerDriverDelegate {
    func serverDriverDidReceiveRequest(request: Request) -> Response
}
```

When you start your `Application`, the application boots whatever is set as its `server`. This means you can assign any class that conforms to the `ServerDriver` to the `server` property on your `Application` and Vapor will boot and use that server without any additional configuration. 

## Extensions

Combining protocol-oriented programming with extensions allows existing code bases to be made compatible with Vapor. Let's pretend we have a company called `Foo` that offers a `FastServer`.

You could create a package called `VaporFooServer` that does something like the following.

```swift
import Foo
import Vapor

public extension Foo.FastServer: Vapor.ServerDriver {	
    var delegate: ServerDriverDelegate?

	func boot(port port: Int) throws {
		self.onRequest { request in
			//convert Foo.FastServer.Request to Vapor.Request
			let response = self.delegate?.serverDriverDidReceiveRequest(request)
			//convert Vapor.Response to Foo.FastServer.Response
			return response
		}

		self.turnOnWithPort(port)
	}

    func halt() {
    	self.turnOff()
    }

}
```

And now you can set the `server` property on your `Application` to be a `Foo.FastServer()`. 

## Drivers

### Server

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

### Router

To be a `RouterDriver`, the class must be able to register handlers for a given route, and then return the appropriate handler for a given route. The router is responsible for parsing URL parameters and matching wildcards and hostnames

```swift
import Foundation

public protocol RouterDriver {
    func route(request: Request) -> Request.Handler?
    func register(hostname hostname: String, method: Request.Method, path: String, handler: Request.Handler)
}
```
