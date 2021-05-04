# ResponseApplySnapshotChunk

The application can choose to refetch chunks and/or ban P2P peers as appropriate.
Tendermint will not do this unless instructed by the application.

``` swift
public struct ResponseApplySnapshotChunk 
```

The application may want to verify each chunk, e.g. by attaching chunk hashes in `Snapshot. metadata` and/or incrementally verifying contents against `appHash`.

When all chunks have been accepted, Tendermint will make an ABCI `Info` call to verify that
`lastBlockAppHash` and `lastBlockHeight` matches the expected values, and record the `appVersion`
in the node state. It then switches to fast sync or consensus and joins the network.

If Tendermint is unable to retrieve the next chunk after some time
(e.g. because no suitable peers are available), it will reject the snapshot
and try a different one via `OfferSnapshot`. The application should be prepared
to reset and accept it or abort as appropriate.

## Initializers

### `init(result:refetchChunks:rejectSenders:)`

The application can choose to refetch chunks and/or ban P2P peers as appropriate.
Tendermint will not do this unless instructed by the application.

``` swift
public init(
        result: Result = .unknown,
        refetchChunks: [UInt32] = [],
        rejectSenders: [String] = []
    ) 
```

The application may want to verify each chunk, e.g. by attaching chunk hashes in `Snapshot. metadata` and/or incrementally verifying contents against `appHash`.

When all chunks have been accepted, Tendermint will make an ABCI `Info` call to verify that
`lastBlockAppHash` and `lastBlockHeight` matches the expected values, and record the `appVersion`
in the node state. It then switches to fast sync or consensus and joins the network.

If Tendermint is unable to retrieve the next chunk after some time
(e.g. because no suitable peers are available), it will reject the snapshot
and try a different one via `OfferSnapshot`. The application should be prepared
to reset and accept it or abort as appropriate.

#### Parameters

  - result: The result of applying this chunk.
  - refetchChunks: Refetch and reapply the given chunks, regardless of Result. Only the listed chunks will be refetched, and reapplied in sequential order=.
  - rejectSenders: Reject the given P2P senders, regardless of Result. Any chunks already applied will not be refetched unless explicitly requested, but queued chunks from these senders will be discarded, and new chunks or other snapshots rejected.

## Properties

### `result`

The result of applying this chunk.

``` swift
public let result: Result
```

### `refetchChunks`

Refetch and reapply the given chunks, regardless of Result.
Only the listed chunks will be refetched, and reapplied in sequential order.

``` swift
public let refetchChunks: [UInt32]
```

### `rejectSenders`

Reject the given P2P senders, regardless of Result.
Any chunks already applied will not be refetched unless explicitly requested,
but queued chunks from these senders will be discarded, and new chunks or other snapshots rejected.

``` swift
public let rejectSenders: [String]
```
