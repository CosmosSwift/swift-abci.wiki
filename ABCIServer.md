# ABCIServer

``` swift
public protocol ABCIServer
```

## Requirements

## init(application:logger:)

``` swift
init(application: ABCIApplication, logger: Logger)
```

## start(host:port:)

``` swift
func start(host: String, port: Int) throws
```

## stop()

``` swift
func stop() throws
```

## incomingMessageProcessor(\_:\_:\_:)

``` swift
func incomingMessageProcessor(_ bytes: [UInt8], _ application: ABCIApplication, _ logger: Logger) -> [UInt8]
```
