# Session

Sessions will be kept track of using the `vapor-session` cookie. The default (and currently only) session driver is `.Memory`.

```swift
if let name = request.session["name"] {
	//name was in session	
}

//store name in session
request.session["name"] = "Vapor"
```