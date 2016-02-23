# Logging

The `Log` class provides a simple interface for logging server events.

```swift
Log.info("Accessing user\(id)")
```

The logger provides six pre-defined logging levels.

```swift
Log.verbose(message)
Log.debug(message)
Log.info(message)
Log.warning(message)
Log.error(message)
Log.fatal(message)
Log.custom(message, label: "MyCustomLabel")
```

## Log Levels

By default, all levels are enabled to facilitate application development. However, logging can be limited (e.g. in production) by passing an array of `Log.Level` enum values to the `Log` class.

```swift
Log.enabledLevels = [.Error, .Fatal]
``` 

## LogDriver

The default logger is the `ConsoleLogger`, which prints all events to the console. The default logger can be overridden by assigning a new custom `LogDriver` to `driver` property on the `Log` class. Visit [Drivers](Driver) to learn more about drivers in Vapor.

```swift
Log.driver = MyCustomerLogger()
```

Custom loggers, such as file or database loggers, can be implemented with the `LogDriver` protocol.

```swift
public protocol LogDriver {
    func log(level: LogLevel, message: String)
}
```



