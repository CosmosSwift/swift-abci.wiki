# ResponseResult

``` swift
public enum ResponseResult<Payload: RequestPayload>
```

## Inheritance

`Codable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `response`

``` swift
case response(_ payload: ResponseWrapper)
```

### `error`

``` swift
case error(_ error: ErrorWrapper)
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
