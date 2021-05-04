# NIOABCIChannelHandler

``` swift
public final class NIOABCIChannelHandler: ChannelInboundHandler 
```

## Inheritance

`ChannelInboundHandler`

## Nested Type Aliases

### `InboundIn`

``` swift
public typealias InboundIn = ByteBuffer
```

### `OutboundOut`

``` swift
public typealias OutboundOut = ByteBuffer
```

## Initializers

### `init(application:logger:)`

``` swift
public init(application: ABCIApplication, logger: Logger) 
```

## Methods

### `channelRead(context:data:)`

``` swift
public func channelRead(context: ChannelHandlerContext, data: NIOAny) 
```

### `errorCaught(context:error:)`

``` swift
public func errorCaught(context: ChannelHandlerContext, error: Error) 
```

### `channelActive(context:)`

``` swift
public func channelActive(context: ChannelHandlerContext) 
```
