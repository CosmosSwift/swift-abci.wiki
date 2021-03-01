# RESTResponse

``` swift
public struct RESTResponse<Payload: Codable>: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `id`

``` swift
let id: Int
```

### `result`

``` swift
let result: Result<Payload, ErrorWrapper>
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
