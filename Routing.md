# Routing

Routing in Vapor is simple and very similar to Laravel.

`main.swift`
```swift
let app = Application()

app.get("welcome") { request in
	return "Hello"
}

//...start server
```

Here we will respond to all requests to `http://example.com/welcome` with the string `"Hello"`. 

## JSON

Responding with JSON is easy.

```swift
app.get("version") { request in
	return ["version": "1.0"]
}
```

This responds to all requests to `http://example.com/version` with the JSON dictionary `{"version": "1.0"}` and `Content-Type: application/json`.

### Complex Responses

Vapor will do its best to infer a Json response from the returned type, but for some more complex examples, particularly on Linux, there are known inference issues.  To circumvent this, you can use the included `Json` type and wrap your response, for example:

```swift
app.get("solar-system") { request in
	let json = [
			"planets" : [
				"mars",
				"venus",
				"jupiter",
				"earth"
			]
	]
	return Json(json)
}
```