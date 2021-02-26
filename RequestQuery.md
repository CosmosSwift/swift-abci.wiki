# RequestQuery

``` swift
public struct RequestQuery<Payload>
```

## Inheritance

`Codable`, `RequestParameters`, [`RequestWrapper`](./RequestWrapper)

## Nested Type Aliases

### `ResponsePayload`

``` swift
public typealias ResponsePayload = ABCIQueryResponse
```

## Initializers

### `init(payload:path:height:prove:)`

``` swift
public init(payload: Payload, path: String, height: Int64, prove: Bool)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `payload`

when not Data, the typed instance of the Payload\`.

``` swift
let payload: Payload
```

### `path`

Path of the request, like an HTTP GET path. Can be used with or in lieu of `data`.

``` swift
let path: String
```

  - Apps MUST interpret `/store` as a query by key on the underlying store.
    The key SHOULD be specified in the data field.

  - Apps SHOULD allow queries over specific types like `/accounts/...` or `/votes/...`.

### `height`

The block height for which you want the query, `0` should return data for the latest commited block.
Note that this is the height of the block containing the application's Merkle root hash, which represents
the state as it was after committing the block at `height - 1`.

``` swift
let height: Int64
```

### `prove`

Return Merkle proof with response, if possible.

``` swift
let prove: Bool
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
