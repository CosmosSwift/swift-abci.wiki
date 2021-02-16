# RESTRequest

``` swift
public struct RESTRequest<Payload: RequestPayload>: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(request:id:)`

``` swift
public init<Request: RequestWrapper>(request: Request, id: Int)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `id`

``` swift
let id: Int
```

### `method`

``` swift
var method: Method
```

### `params`

``` swift
let params: RequestWrapper
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
