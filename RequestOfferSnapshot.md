# RequestOfferSnapshot

``` swift
public struct RequestOfferSnapshot 
```

## Initializers

### `init(snapshot:appHash:)`

``` swift
public init(snapshot: Snapshot, appHash: Data) 
```

## Properties

### `snapshot`

The snapshot offered for restoration.

``` swift
public let snapshot: Snapshot
```

### `appHash`

The light client-verified app hash for this height, from the blockchain.

``` swift
public let appHash: Data
```
