# Logging

The `Log` class provides a simple interface for logging server events.

```swift
Log.info("Accessing user\(id)")
```

The logger provides six pre-defined logging levels.

```swift
Log.verbose(info)
Log.debug(info)
Log.info(info)
Log.warning(info)
Log.error(info)
Log.fatal(info)
Log.custom(info, label: "MyCustomLabel")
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



