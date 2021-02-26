# RESTResponse

``` swift
public struct RESTResponse<Payload: RequestParameters>: Codable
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
let result: ResponseResult<Payload>
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
