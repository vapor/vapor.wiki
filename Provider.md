# Providers

Providers are a simple but powerful concept in Vapor that allow you to easily add functionality to your `Application`.

## Adding a Provider

To add a provider, simply append that provider to the `providers` array on your `Application`.

```swift
import Vapor
import VaporStencil

let app = Application()
app.providers.append(VaporStencil.Provider)
```

The above example demonstrates adding `VaporStencil` to your project. By adding a `Provider`, all of the necessary setup for using a package is done automatically. 

## Protocol

Conforming to the `Provider` protocol is simple.

```swift
public protocol Provider {
	static func boot(application: Application)
}
```

By convention, packages offering a `Provider` will have a class `Provider` at the root level of the module that conforms to `Vapor.Provider`.

`MyVaporPackage`
```swift
public class Provider: Vapor.Provider {
	public class func boot(application: Application) {
		//setup here...
	}
}
```

The provider is now publically available to anyone that imports your module. They can add the `Provider` to their `Application` by appending it to the `providers` array.

```swift
app.providers.append(MyVaporPackage.Provider)
```

## Sample

To demonstrate what a `Provider` might do, let's take a look at the `VaporStencil` provider.

`VaporStencil/Provider.swift`
```swift
import Vapor

public class Provider: Vapor.Provider {

	public static func boot(application: Application) {
		View.renderers[".stencil"] = StencilRenderer()
	}

}
```

Here the `Provider` automatically sets the `View` renderer for `.stencil` files to a `StencilRenderer()` instance.