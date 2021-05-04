# ResponseOfferSnapshot

`OfferSnapshot` is called when bootstrapping a node using state sync.
The application may accept or reject snapshots as appropriate.
Upon accepting, Tendermint will retrieve and apply snapshot chunks via `ApplySnapshotChunk`.
The application may also choose to reject a snapshot in the chunk response,
in which case it should be prepared to accept further `OfferSnapshot` calls.

``` swift
public struct ResponseOfferSnapshot 
```

Only `appHash` can be trusted, as it has been verified by the light client.
Any other data can be spoofed by adversaries, so applications should employ
additional verification schemes to avoid denial-of-service attacks.
The verified `appHash` is automatically checked against the restored application
at the end of snapshot restoration.

## Initializers

### `init(result:)`

`OfferSnapshot` is called when bootstrapping a node using state sync.
The application may accept or reject snapshots as appropriate.
Upon accepting, Tendermint will retrieve and apply snapshot chunks via `ApplySnapshotChunk`.
The application may also choose to reject a snapshot in the chunk response,
in which case it should be prepared to accept further `OfferSnapshot` calls.

``` swift
public init(result: Result = .unknown) 
```

Only `appHash` can be trusted, as it has been verified by the light client.
Any other data can be spoofed by adversaries, so applications should employ
additional verification schemes to avoid denial-of-service attacks.
The verified `appHash` is automatically checked against the restored application
at the end of snapshot restoration.

#### Parameters

  - result: The result of the snapshot offer.

## Properties

### `result`

The result of the snapshot offer.

``` swift
public let result: Result
```
