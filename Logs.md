# Logging

The `Log` class provides a simple interface for logging server events.

```swift
Log.info("Accessing user\(id)")
```

The logger provides six pre-defined logging levels.

```swift
Log.verbose("This is a verbose level message")
Log.debug("This is a debug level message")
Log.info("This is an info level message")
Log.warning("This is an warning level message")
Log.error("This is an error level message")
Log.fatal("This is a fatal level message")
Log.custom("This is an info level message", label: "MyCustomLabel")
```

## Log Levels

By default, all levels are enabled to facilitate application development. However, logging can be limited (e.g. in production) simply by passing an array of `Log.Level` enum values to the `Log` class:

```swift
Log.enabledLevels = [.Error, .Fatal]
``` 

## LogDriver

The default logger is the `ConsoleLogger`, which prints all events to the console. The default logger can be overridden simply by assigning a new custom `LogDriver` to `driver` property on the `Log` class. Visit [Drivers](Driver) to learn more.

```swift
Log.driver = MyCustomerLogger()
```

Custom loggers, such as file or database loggers, can be implemented with the `LogDriver` protocol.

```swift
public protocol LogDriver {
    func log(level: LogLevel, message: String)
}
```



