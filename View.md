# Views

You can also respond with HTML pages.

```swift
Route.get("/") { request in
	return View(path: "index.html")
}
```

Or [Stencil](https://github.com/kylef/Stencil) templates.

`index.stencil`

```mustache
<html>
	<h1>{{ message }}</h1>
</html>
```

```swift
Route.get("/") { request in
	return View(path: "index.stencil", context: ["message": "Hello"])
}
```

If you have `VaporStencil` added, just put the View file in the `Resources` folder at the root of your project and it will be served.

## Stencil

To add `VaporStencil`, add the following package to your `Package.swift`.

`Package.swift`
```swift
.Package(url: "https://github.com/tannernelson/vapor-stencil.git", majorVersion: 0)
```

Then set the `StencilRenderer()` on your `View.renderers` for whatever file extensions you would like to be rendered as `Stencil` templates.

`main.swift`
```swift
import VaporStencil

//set the stencil renderer
//for all .stencil files
View.renderers[".stencil"] = StencilRenderer()
```