# Routing

Routing in Vapor is simple and expressive.

`main.swift`
```swift
let app = Application()

app.get("welcome") { request in
	return "Hello"
}

//...start server
```

Here we will respond to all GET requests to `http://example.com/welcome` with the string `"Hello"`. 

## JSON

Responding with JSON is easy.

```swift
app.get("version") { request in
	return Json(["version": "1.0"])
}
```

This responds to all requests to `http://example.com/version` with the JSON dictionary `{"version": "1.0"}` and `Content-Type: application/json`.

## Route Parameters

Vapor offers an intuitive and type-safe method for specifying route parameters inspired by [Frank](https://github.com/nestproject/Frank).

```swift
app.get("hello", String) { request, name in 
	return "Hello \(name)"
}
```

Here we will respond to all GET requests to `http://example.com/hello/<name>` with the string `"Hello <name>"`. `String` is the most generic Type that can be specified, and will catch all matching requests.

### Int parameters

Sometimes the route handler should only run if certain criteria is met. For instance, verifying that the identifier passed for a certain user is an integer. This can be done easily with Vapor's type-safe routing.

```swift
app.get("users", Int) { request, userId in
	guard let user = User.find(userId) else {
		throw UserError.NotFound
	}

	return "Hello \(user.name)"
}
```

Simply pass `Int` instead of `String`, and Vapor will only run your request handler if the request matches.

### String Initializable

Since Vapor's type-safe routing is protocol-oriented, you can extend this type inference to your own data structures. Any type that conforms to `Vapor.StringInitializable` can be passed as a route parameter.

Take the following example of allowing `User` to conform to `StringInitializable`.

```swift
extension User: StringInitializable {
	init?(from string: String) throws {
		guard let int = Int(string) else {
			self = nil //Vapor will throw an Abort.InvalidRequest
		}

		guard let user = User.find(int) else {
			throw UserError.NotFound
		}

		self = user
	}
}
```

Now requesting a `User` is expressive and concise.

```swift
app.get("users", User) { request, user in
	return "Hello \(user.name)"
}
```

Note: Returning `nil` during `init?(from string: String)` will cause Vapor to throw an Invalid Request error. This can be used as convenient a shortcut for default behavior. 

## Groups

Prefix a group of routes with a common string using `group(_: String)`.

```swift
app.group("v1") {
	app.get("users") { request in
		return User.all
	}
}
```

This route will run when `http://example.com/v1/users` is requested.

## Host

By default all routes respond to any host. You can limit this behavior, or specify different hosts for different routes by using `host(_: String)`

```swift
app.host("qutheory.io") {
	app.get("/") { request in
		return "Welcome!"
	}
}
```

This route will only run when `http://qutheory.io/` is visited. 

## Caveats

Type-safe routing only supports up to five parameters.

```swift
app.get("users", User, "posts", Post, "comments") { request, user, post in 
	//this is the maximum
}
```

Exceeding five parameters is unlikely if you use `app.group` and `app.host`. You can also include slashes in fixed route sections. 

```swift
app.get("v1/users", User, "resources/written/posts", Post) { request, user, post in 
	//only four parameters used here
}
```

Additionally, due to a [bug](https://bugs.swift.org/browse/SR-899) in the compiler, `.self` is sometimes required after type names. To circumvent this, you can trick the compiler by using:

```swift
let Int = Swift.Int.self
let String = Swift.String.self
```

Support the Swift evolution [pull request](https://github.com/apple/swift-evolution/pull/197) to fix this behavior.

## Custom Routing

Vapor still supports traditional routing for custom use-cases or long URLs. 

```swift
app.get("users/:user_id") { request in
	request.parameters["user_id"] // Optional<String>
}
```