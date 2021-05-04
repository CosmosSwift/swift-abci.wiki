# RequestQuery

``` swift
public struct RequestQuery<Payload> 
```

## Initializers

### `init(path:data:height:prove:)`

``` swift
public init(path: String, data: Payload, height: Int64? = nil, prove: Bool = false) 
```

## Properties

### `data`

when not Data, the typed instance of the Payload\`.

``` swift
public let data: Payload
```

### `path`

Path of the request, like an HTTP GET path. Can be used with or in lieu of `data`.

``` swift
public let path: String
```

  - Apps MUST interpret `/store` as a query by key on the underlying store.
    The key SHOULD be specified in the data field.

  - Apps SHOULD allow queries over specific types like `/accounts/...` or `/votes/...`.

### `height`

The block height for which you want the query, `0` should return data for the latest commited block.
Note that this is the height of the block containing the application's Merkle root hash, which represents
the state as it was after committing the block at `height - 1`.

``` swift
@StringBackedInt public var height: Int64
```

### `prove`

Return Merkle proof with response, if possible.

``` swift
public let prove: Bool
```
