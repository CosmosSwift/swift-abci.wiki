# KeyValueStoreApp

``` swift
public final class KeyValueStoreApp 
```

## Inheritance

[`ABCIApplication`](./ABCIApplication)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `echo(request:)`

``` swift
public func echo(request: RequestEcho) -> ResponseEcho 
```

### `info(request:)`

``` swift
public func info(request: RequestInfo) -> ResponseInfo 
```

### `initChain(request:)`

``` swift
public func initChain(request: RequestInitChain) -> ResponseInitChain 
```

### `query(request:)`

``` swift
public func query(request: RequestQuery<Data>) -> ResponseQuery<Data> 
```

### `beginBlock(request:)`

``` swift
public func beginBlock(request: RequestBeginBlock) -> ResponseBeginBlock 
```

### `checkTx(request:)`

``` swift
public func checkTx(request: RequestCheckTx) -> ResponseCheckTx 
```

### `deliverTx(request:)`

``` swift
public func deliverTx(request: RequestDeliverTx) -> ResponseDeliverTx 
```

### `endBlock(request:)`

``` swift
public func endBlock(request: RequestEndBlock) -> ResponseEndBlock 
```

### `commit()`

``` swift
public func commit() -> ResponseCommit 
```

### `listSnapshots()`

``` swift
public func listSnapshots() -> ResponseListSnapshots 
```

### `offerSnapshot(request:)`

``` swift
public func offerSnapshot(request: RequestOfferSnapshot) -> ResponseOfferSnapshot 
```

### `loadSnapshotChunk(request:)`

``` swift
public func loadSnapshotChunk(request: RequestLoadSnapshotChunk) -> ResponseLoadSnapshotChunk 
```

### `applySnapshotChunk(request:)`

``` swift
public func applySnapshotChunk(request: RequestApplySnapshotChunk) -> ResponseApplySnapshotChunk 
```
