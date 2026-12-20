# LoggerKit

![Build][BuildStatusBadge]
[![Documentation][DocumentationBadge]][DocumentationLink]
[![Swift 6 compatible][Swift6Badge]][SwiftLink]
![Supported platforms][PlatformsBadge]
![Swift Package Manager][SPMBadge]
![License][LicenseBadge]
![GitHub Release][GitHubReleaseBadge]

A customizable, extensible Swift logging library for Apple platforms and Linux.

## Features

- Write to Apple's unified logging system with `ConsoleLogger`.
- Write to files or custom streams with `StreamedLogger`.
- Send messages to multiple logging engines with `CombinedLogger`.
- Use synchronous logging or async/await APIs with `Sendable` arguments.
- Configure log-level filtering, categories, and message formatting.
- Rotate log files by size with a configurable retention count.
- Extend logging through custom engines, streams, message constructors, and file-data transformers.

## Requirements

- Swift 6.0 or later.
- iOS 13.0+, tvOS 13.0+, or macOS 10.15+ for Apple platforms.
- Xcode 16.0 or later when building with Xcode.
- Linux with a Swift 6 toolchain.

`ConsoleLogger` is available only where the `os` module can be imported. File and custom-stream logging are also available on Linux.

## Installation

### Swift Package Manager

Add LoggerKit to your package dependencies:

```swift
dependencies: [
    .package(url: "https://github.com/cheisesu/LoggerKit.git", from: "0.1.2")
]
```

Then add the library product to your target:

```swift
.target(
    name: "YourTarget",
    dependencies: [
        .product(name: "LoggerKit", package: "LoggerKit")
    ]
)
```

In Xcode, use **File > Add Package Dependencies**, enter the repository URL above, and select the `LoggerKit` product.

## Usage

### Console logging

On Apple platforms, create a console logger and write messages from synchronous code:

```swift
import LoggerKit

let logger = ConsoleLogger(
    subsystem: "com.example.app",
    defaultCategory: "App"
)

logger.write("Application started")
logger.write("Loaded", 12, "items", category: "Storage", logType: .info)
logger.write("Unable to load data", logType: .error)
```

Messages go to Apple's unified logging system and can be viewed in Console.app. The default formatter includes the category, log type, source file, and line number. You can override `separator` and `terminator` as you would with `print`.

### Async logging

Use `writeAsync` in asynchronous code. Its arguments must conform to `Sendable`:

```swift
func logRefresh(using logger: any LoggerEngine) async {
    await logger.writeAsync("Refresh started", category: "Sync", logType: .info)
    await logger.writeAsync("Refreshed", 12, "items", category: "Sync")
}
```

`ConsoleLogger` and `StreamedLogger` also provide `setLogLevel(_:)` and `currentLogLevel()` for async access. Use their `logLevel` property from synchronous code.

### File logging and rotation

Create a file stream and pass it to a streamed logger. This example uses a temporary directory; choose an appropriate persistent directory when retaining application logs.

```swift
import Foundation
import LoggerKit

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("application.log")
let fileStream = try FileLoggerStream(
    fileURL,
    fileLimits: 1024 * 1024,
    fileTransferPolicy: .counting(maxCount: 5)
)
let fileLogger = StreamedLogger(
    defaultCategory: "App",
    stream: fileStream
)

fileLogger.write("Application started")
```

The parent directory must already exist. Initialization can throw if the file cannot be created or opened.

Here, rotation occurs when the file reaches or exceeds 1 MiB. The retention count includes the active file: `maxCount: 5` keeps `application.log` and up to four numbered archives. A message can push the file beyond the threshold before rotation occurs. Omitting `fileTransferPolicy` disables rotation.

### Multiple destinations

To send the same message to the console and the file logger created above, combine the engines on Apple platforms:

```swift
let logger = CombinedLogger(
    ConsoleLogger(defaultCategory: "App"),
    fileLogger
)

logger.write("Written to both destinations", logType: .error)
```

Each engine applies its own formatting and log-level filter. `CombinedLogger.writeAsync` forwards messages concurrently and waits for all engines to finish.

### Log-level filtering

Both console and streamed loggers default to `.default`, which accepts all built-in log types. Filtering compares raw values in this order:

```text
default < info < debug < error < fault
```

For example, set `logLevel: .error` in the initializer to accept only `.error` and `.fault`. Setting `.debug` excludes `.default` and `.info`.

### Message formatting and categories

Choose which metadata to include with `DefaultLoggerMessageConstructor`:

```swift
let constructor = DefaultLoggerMessageConstructor(
    options: [.printCategory, .printFile, .printLine]
)
let logger = StreamedLogger(
    defaultCategory: "App",
    messageConstructor: constructor,
    stream: fileStream
)
```

Strings can be used directly as categories. For your own category types, conform to `LoggerCategory` and provide `rawLoggerCategory: String`.

For further customization, implement `LoggerMessageConstructor`, `LogTypeStringConvertible`, `LoggerStream`, or `LoggerEngine`. File streams also accept `FileLoggerStreamTransformable` implementations through `addTransformer(_:)`.

## Example and development

The [example executable](Sources/Example/main.swift) demonstrates concurrent logging, file rotation, and combining engines. It writes to `~/Desktop/example.log`; ensure that directory exists or adjust the example's file URL before running it.

From the repository root:

```sh
swift run Example
swift test
```

## Links

- [API documentation][DocumentationLink]
- [Example source](Sources/Example/main.swift)
- [Releases](https://github.com/cheisesu/LoggerKit/releases)

## Author

Dmitrii Shelonin, [cheisesu@gmail.com](mailto:cheisesu@gmail.com)

## License

LoggerKit is available under the MIT license. See [LICENSE](LICENSE) for details.

[BuildStatusBadge]: https://img.shields.io/github/actions/workflow/status/cheisesu/LoggerKit/pr-test.yml?style=flat-square&label=Build&labelColor=gray
[SwiftLink]: https://developer.apple.com/swift/
[Swift6Badge]: https://img.shields.io/badge/Swift-6-F05138?style=flat-square&labelColor=gray
[GitHubReleaseBadge]: https://img.shields.io/github/v/release/cheisesu/LoggerKit?style=flat-square&labelColor=gray&color=blue&label=Release
[LicenseBadge]: https://img.shields.io/github/license/cheisesu/LoggerKit?style=flat-square&labelColor=gray&label=License
[PlatformsBadge]: https://img.shields.io/badge/Platforms-iOS%7CtvOS%7CmacOS%7CLinux-999?style=flat-square&labelColor=gray
[DocumentationBadge]: https://img.shields.io/github/actions/workflow/status/cheisesu/LoggerKit/docc.yml?style=flat-square&label=Docs&labelColor=gray
[DocumentationLink]: https://loggerkit.dmitrii-shelonin.com
[SPMBadge]: https://img.shields.io/badge/SPM-Compatible-F05138?style=flat-square&labelColor=gray
