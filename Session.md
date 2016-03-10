# Session

Sessions will be kept track of using the `vapor-session` cookie. The default session driver is `MemorySessionDriver`. You can build your own session drivers by conforming to `SessionDriver`.

```swift
if let name = request.session?["name"] {
	//name was in session	
}

//store name in session
request.session?["name"] = "Vapor"
```

Note that `request.session` is an optional. If the `SessionMiddleware` hasn't done its pass on the `Request` this will not have been set yet.