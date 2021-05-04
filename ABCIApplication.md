# ABCIApplication

ABCI apps should comply to the following protocol.

``` swift
public protocol ABCIApplication 
```

## Default Implementations

### `echo(request:)`

``` swift
public func echo(request: RequestEcho) -> ResponseEcho 
```

### `flush()`

``` swift
public func flush() 
```

## Requirements

### echo(request:​)

Echoes a string to test an abci client/server implementation.

``` swift
func echo(request: RequestEcho) -> ResponseEcho
```

#### Parameters

  - request: `Echo` ABCI message request.

#### Returns

`Echo` ABCI message response.

### flush()

Signals that messages queued on the client should be flushed to the server.

``` swift
func flush()
```

`flush` is called periodically to ensure asynchronous requests are actually sent,
and is called immediately to make a synchronous request, which returns when
the `flush` response comes back.

### info(request:​)

Returns information about the application state.

``` swift
func info(request: RequestInfo) -> ResponseInfo
```

Used to sync Tendermint with the application during a handshake that happens on startup.
A stateful application should alway return `lastBlockHash` and `lastBlockHeight` to prevent Tendermint
from replaying from the beginning. If `lastBlockHeight` == 0, Tendermint will call `initChain`.

NOTICE:

  - Called when the app first starts.

  - The returned `appVersion` will be included in the `Header` of every block.

  - Tendermint expects `lastBlockAppHash` and `lastBlockHeight` to be updated during `Commit`,
    ensuring that `Commit` is never called twice for the same block height.

#### Parameters

  - request: `Info` ABCI message request.

#### Returns

`Info` ABCI message response.

### initChain(request:​)

Initializes the chain.

``` swift
func initChain(request: RequestInitChain) -> ResponseInitChain
```

This allows the app to decide if it wants to accept the initial validator set proposed by tendermint
(ie. in the genesis file), or if it wants to use a different one, perhaps computed based on some
application specific information in the genesis file.

NOTICE:

  - Called only once usually at genesis or when the block height is 0.

  - If `ResponseInitChain.validators` is empty, the initial validator set will be `RequestInitChain.validators`.

  - If `ResponseInitChainQuery.validators` is not empty, it will be the initial validator set regardless of what is in `RequestInitChain.validators`.

#### Parameters

  - request: `InitChain` ABCI message request.

#### Returns

`InitChain` ABCI message response.

### query(request:​)

Queries data from the application at current or past height.

``` swift
func query(request: RequestQuery<Data>) -> ResponseQuery<Data>
```

A Merkle proof may be returned with a self-describing `type` property to support many types of Merkle trees and encoding formats.

#### Parameters

  - request: `Query` ABCI message request.

#### Returns

`Query` ABCI message response.

### beginBlock(request:​)

Signals the beginning of a new block.

``` swift
func beginBlock(request: RequestBeginBlock) -> ResponseBeginBlock
```

NOTICE:

  - Called prior to any `DeliverTx` message.

  - The header contains the height, timestamp, and more - it exactly matches the Tendermint block header.

  - `RequestBeginBlock.lastCommitInfo` and `RequestBeginBlock.byzantineValidators` can be used to determine rewards and punishments for the validators.

  - Validators here do not include public keys.

#### Parameters

  - request: `BeginBlock` ABCI message request.

#### Returns

`BeginBlock` ABCI message response.

### checkTx(request:​)

Checks transactions before letting the local node insert them in its  mempool.

``` swift
func checkTx(request: RequestCheckTx) -> ResponseCheckTx
```

Technically optional, since `CheckTx` is not involved in processing blocks.
The transactions may come from an external user or another node.
`CheckTx` need not execute the transaction in full, but rather a light-weight
yet stateful validation, like checking signatures and account balances,
but not running code in a virtual machine.
Transactions where `ResponseCheckTx.code` is not zero will be rejected.
They will not be broadcasted to other nodes or included in a proposal block.

#### Parameters

  - request: `CheckTx` ABCI message request.

#### Returns

`CheckTx` ABCI message response.

### deliverTx(request:​)

Executes transactions in full.

``` swift
func deliverTx(request: RequestDeliverTx) -> ResponseDeliverTx
```

Transactions where `ResponseCheckTx.code` is not zero will be rejected.

#### Parameters

  - request: `DeliverTx` ABCI message request.

#### Returns

`DeliverTx` ABCI message response.

### endBlock(request:​)

Signals the end of a block.

``` swift
func endBlock(request: RequestEndBlock) -> ResponseEndBlock
```

Called after all transactions, prior to `Commit`.
Validator updates returned by block `H` impact blocks `H+1`, `H+2` and `H+3`, but only
affects changes on the validator set of `H+2`:

  - `H+1`: `nextValidatorHash`.

  - `H+2`: `validatorHash` and thus the validator set.

  - `H+3`: `lastCommitInfo` ie. the last validator set.
    Consensus params returned for block `H` apply for block `H+1`.

#### Parameters

  - request: `EndBlock` ABCI message request.

#### Returns

`EndBlock` ABCI message response.

### commit()

Persists the application state.

``` swift
func commit() -> ResponseCommit
```

Optionally return a Merkle root hash of the applications state.
`ResponseCommit.data` is included as the `Header.appHash` in the next block.
Later calls to `Query` can return proofs about the application state anchored in this Merkle root hash

NOTICE:

  - Developers can return whatever they want here (nothing, a constant string, etc.), so long as it is deterministic
    It must be a function of what came from `BeginBlock`, `DeliverTx` and `EndBlock` messages.
    Use `ResponseCommit.retainHeight` with caution. If all nodes in the network remove historical blocks then data is permanently lost,
    and no new node will be able to join the network and bootstrap. Historical blocks may also be required for other purposes, e.g. auditing,
    replay of non-persisted heights, light client verification and so on.

#### Parameters

  - request: `Commit` ABCI message request.

#### Returns

`Commit` ABCI message response.

### listSnapshots()

Used during state sync to discover available snapshots on peers.

``` swift
func listSnapshots() -> ResponseListSnapshots
```

#### Returns

`ListSnapshot` ABCI message response.

### offerSnapshot(request:​)

`OfferSnapshot` is called when bootstrapping a node using state sync.
The application may accept or reject snapshots as appropriate.
Upon accepting, Tendermint will retrieve and apply snapshot chunks via `ApplySnapshotChunk`.
The application may also choose to reject a snapshot in the chunk response,
in which case it should be prepared to accept further `OfferSnapshot` calls.

``` swift
func offerSnapshot(request: RequestOfferSnapshot) -> ResponseOfferSnapshot
```

Only `appHash` can be trusted, as it has been verified by the light client.
Any other data can be spoofed by adversaries, so applications should employ
additional verification schemes to avoid denial-of-service attacks.
The verified `appHash` is automatically checked against the restored application
at the end of snapshot restoration.

#### Parameters

  - request: `OfferSnapshot` ABCI message request.

#### Returns

`OfferSnapshot` ABCI message response.

### loadSnapshotChunk(request:​)

Used during state sync to retrieve snapshot chunks from peers.

``` swift
func loadSnapshotChunk(request: RequestLoadSnapshotChunk) -> ResponseLoadSnapshotChunk
```

#### Parameters

  - request: `LoadSnapshotChunk` ABCI message request.

#### Returns

`LoadSnapshotChunk` ABCI message response.

### applySnapshotChunk(request:​)

The application can choose to refetch chunks and/or ban P2P peers as appropriate.
Tendermint will not do this unless instructed by the application.

``` swift
func applySnapshotChunk(request: RequestApplySnapshotChunk) -> ResponseApplySnapshotChunk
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

  - request: `ApplySnapshotChunk` ABCI message request

#### Returns

`ApplySnapshotChunk` ABCI message response
