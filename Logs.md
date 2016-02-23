#Logging#

Vapor includes a flexible Logger allowing messages to be logged simply by calling the following static `Log` methods:

```swift
Log.verbose("This is a verbose level message")
Log.debug("This is a debug level message)
Log.info("This is an info level message")
Log.warning("This is an warning level message")
Log.error("This is an error level message")
Log.fatal("This is a fatal level message")
Log.custom("This is an info level message", label: "MyCustomLabel")
```

##Log Levels##

Messages can be logged at the following levels: `Verbose`, `Debug`, `Info`, `Warning`, `Error`, `Fatal` and `Custom`.

By default, all logs levels are enabled to facilitate application development. However, logging can be limited (e.g. in production) simply by passing an array of `LogLevel` values to the `Log` class:

```swift
Log.enabledLevels = [.Error, .Fatal]
``` 

##Implementing Customer Loggers##

The default logger is currently the `ConsoleLogger`, which logs all events to the console. The default logger can be overridden simply by assigning a new custom `Logger` to the `Log` class:

```swift
Log.driver = MyCustomerLogger()
``

Custom loggers, such as file or database loggers, must implement the following `Logger` protocol:

```swift
public protocol Logger {
    func log(level: LogLevel, message: String)
}
```




