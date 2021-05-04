# RequestCheckTx

``` swift
public struct RequestCheckTx 
```

## Initializers

### `init(tx:type:)`

``` swift
public init(tx: Data, type: CheckTxType) 
```

## Properties

### `tx`

The request transaction bytes.

``` swift
public let tx: Data
```

### `type`

The type of `CheckTx` request. At present there are two possible values.
`new`, used when a full check is required and `recheck`, wheh the mempool
is initiating a normal recheck of a transaction.

``` swift
public let type: CheckTxType
```
