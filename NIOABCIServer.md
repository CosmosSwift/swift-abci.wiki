# NIOABCIServer

``` swift
public final class NIOABCIServer: ABCIServer
```

## Inheritance

[`ABCIServer`](/ABCIServer)

## Initializers

### `init(application:logger:)`

Creates a new ABCI server

``` swift
public init(application: ABCIApplication, logger: Logger)
```

## Properties

### `group`

``` swift
let group: EventLoopGroup
```

### `bootstrap`

``` swift
let bootstrap: ServerBootstrap
```

### `logger`

``` swift
let logger: Logger
```

## Methods

### `start(host:port:)`

Starts the server.

``` swift
public func start(host: String, port: Int) throws
```

#### Parameters

  - host: - host: The host as a string. It can be an ip address.
  - port: - port: The port on which the server is listening.

### `stop()`

Stop server

``` swift
public func stop() throws
```
