# ABCIServer

``` swift
public protocol ABCIServer 
```

## Default Implementations

### `init(application:)`

``` swift
public init(application: ABCIApplication) 
```

### `start()`

``` swift
public func start() throws 
```

### `start(host:)`

``` swift
public func start(host: String = "127.0.0.1") throws 
```

### `start(port:)`

``` swift
public func start(port: Int) throws 
```

## Requirements

### init(application:​logger:​)

``` swift
init(application: ABCIApplication, logger: Logger)
```

### start(host:​port:​)

``` swift
func start(host: String, port: Int) throws
```

### stop()

``` swift
func stop() throws
```
