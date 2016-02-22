# Controllers

Controllers are great for keeping your code organized. `Route` directives can take whole controllers or controller methods as arguments instead of closures.

`main.swift`
```swift
app.get("heartbeat", closure: HeartbeatController().index)
```

To pass a function name as a closure like above, the closure must have the function signature 

```swift
func index(request: Request) -> ResponseConvertible
```

Here is an example of a controller for returning an API heartbeat.

`HearbeatController.swift`
```swift
import Vapor

class HeartbeatController: Controller {

	override func index(request: Request) -> AnyObject {
		return ["lub": "dub"]
	}

}
```

Here the `HeartbeatControllers`'s index method will be called when `http://example.com/heartbeat/alternate` is visited.

## Single Resource

Resource controllers take advantage of CRUD-like `index`, `show`, `store`, `update`, `destroy` methods to make setting up REST APIs easy.

```swift
app.resource("user", controller: UserController()) 
```

This will create the appropriate `GET`, `POST`, `DELETE`, etc methods for individual and groups of users. 


### Nested Resources

You can also create nested resources for one to many relationships. For example, a "company" can have multiple "users".
This can be achieved by using dot notation in the path, as follows:

```swift
app.resource("company.user", controller: CompanyUserController())
```

This will create appropriate nested `GET`, `POST`, `DELETE`, etc methods, for example:

- .Get /company/:company_id/user - an index of users at a specific company
- .Get /company/:company_id/user/:id - a specific user at a specific company

You can now access these parameters in a controller, as follows:

```swift
let companyId = request.parameters["company_id"]
let userId = request.parameters["id"] //Note: The final parameter is always `id`.
```
