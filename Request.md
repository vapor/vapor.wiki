# Request

Every route call gets passed a `Request` object. This can be used to grab query and path parameters.

This is a list of the properties available on the request object.

```swift
let method: Method
var parameters: [String: String] //URL parameters like id in user/:id
var data: Data //GET or POST data
var cookies: [String: String]
var session: Session
```

## Data

To access JSON, Query, and form-encoded data from the `Request`.

```swift
app.post("hello") { request in
	guard let name = request.data["name"]?.string {
		return "Please include a name"
	}

	return "Hello, \(name)!"
}
```