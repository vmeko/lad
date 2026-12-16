# lad

Build [zap](https://pkg.go.dev/go.uber.org/zap) loggers with console output, rotating files and optional standard-library log redirection. The module is `github.com/vmeko/lad`. See [go.mod](go.mod) for the Go requirement and [Meko's macOS build guide](../meko/docs/MACOS11.md) for the separate compatibility build.

## Installation

```sh
go get github.com/vmeko/lad
```

## Local logger

Use `New` in libraries and tests to keep the process-wide logger unchanged. With no output configured, lad uses a colored console at debug level.

```go
package main

import "github.com/vmeko/lad"

func main() {
    logger, err := lad.New(
        lad.WithConsole(lad.ConsoleConfig{Level: lad.DebugLevel, Colored: true}),
        lad.WithFile(lad.FileConfig{
            Level: lad.InfoLevel, Filename: "./logs/app.log",
            MaxSizeMB: 200, MaxBackups: 10, MaxAgeDays: 30, Compress: true,
        }),
        lad.WithCaller(),
        lad.WithStacktrace(lad.ErrorLevel),
    )
    if err != nil {
        panic(err)
    }
    defer func() { _ = lad.Sync(logger) }()
    logger.Info("service started")
}
```

File output uses lumberjack for rotation. The default encoding is `lad.JSONEncoding`. Use `lad.ConsoleEncoding` for human-readable files. Set `WithCallerPathFrom` to shorten caller paths, or `WithCallerSkip` to account for logging wrappers.

## Global logger

`InitGlobal(opts ...Option) error` installs the logger for the process. `MustInitGlobal` panics on configuration errors and returns no value. Access the logger through `L()` or `S()`. Call the undo function when redirecting the standard library's `log` output temporarily.

```go
package main

import (
    "log"

    "github.com/vmeko/lad"
)

func main() {
    lad.MustInitGlobal()
    defer func() { _ = lad.Sync(lad.L()) }()
    undo, err := lad.RedirectStdLogAt(lad.L(), lad.InfoLevel)
    if err != nil {
        panic(err)
    }
    defer undo()
    log.Print("ready")
    lad.S().Infow("request", "path", "/health")
}
```

See [logger options and lifecycle](lad.go), [structured fields](field.go), [error helpers](error.go) and [tests](lad_test.go). Run `go test ./...` from this directory.

[MIT license](LICENSE)
