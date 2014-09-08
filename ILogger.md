The `ILogger<T>` is a logging abstraction for a given type which should be used for logging anything and everything. The implementation uses Serilog and writes to console, file and memory sinks. The memory sink is used to display log events in the web UI.

## Methods

### `void Log(LogLevel logLevel, string message, params object[] propertyValues)`
Writes the given `message` to the log under the `logLevel`provided. Specify any attached values in the `propertyValues` array. For example, `Log(LogLevel.Warn, "Could not find {Path}.", somePathVariable);`.

### `void Log(LogLevel logLevel, Exception exception, string message, params object[] propertyValues)`
Same as above, but also attaches an exception instance to the message.