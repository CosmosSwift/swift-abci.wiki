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
let snapshot: Snapshot
```

### `appHash`

The light client-verified app hash for this height, from the blockchain.

``` swift
let appHash: Data
```
