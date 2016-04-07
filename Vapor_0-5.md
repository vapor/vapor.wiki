Update: April Fools :) This document is in fact a great example of some of the horrible things about web development that Vapor is trying to make better.

# Vapor 0.5 Release Notes

## Revolutionary New Syntax

Dubbed "Just Simple" or JS for short, Vapor 0.5's groundbreaking new syntax lays the foundation for a new era of server side applications. It's our most perfect, innovative product yet and we think you're really going to love it. 

### VaporType

It all starts with our new state-of-the-art data structure, `VaporType`.

```swift
typealias VaporType = Any
```

This new type allows for an unparelleled level of dynamic programming. Take the following example of Swift code without `VaporType`.

```swift
var user = User(name: "John")
user = "Jane" //ERROR
```

Here we see an incredibly common error that has plagued almost every Swift developer. The problem starts when the compiler assumes that `user` is of type `User` on the first line of the example. From here, the compiler is confused when we try to assign the name "Jane" to the same variable. In this situation, the compiler is not intelligent enough to understand that "Jane" is a perfectly valid user's name.

Take a look at how `VaporType` perfectly solves this problem. 

```swift
var user: VaporType = User(name: "John")
user = "Jane"
```

Here the programmer clearly has unprecedented flexibility--perfection. 

### How Does It Work?

`VaporType` works by bypassing the compiler's incredulous type checking system. Although type checking can be useful for toy projects and experiments, no real developer wants to work in such a draconian environment.

APIs are a great example of where this improved flexiblity shines. Take a look at the elegant syntax for accessing request data through `VaporType`.

```swift
func update(request: VaporType, user: VaporType) throws -> VaporType {
    (user as! User).name = (((request as! Request).data as! Request.Data).json as! Json).string!
    (user as! User).save()
    return "User updated"
}
```

`as!` and `VaporType` are a perfect combination. By moving crashes to runtime with the `as!` operator, builds pass more often and you get to ship more code. 

Here's to making server side web apps a more perfect place.

- The Vapor Team