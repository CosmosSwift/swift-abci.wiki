# RequestCheckTx

``` swift
public struct RequestCheckTx
```

## Properties

### `tx`

The request transaction bytes.

``` swift
let tx: Data
```

### `type`

The type of `CheckTx` request. At present there are two possible values.
`new`, used when a full check is required and `recheck`, wheh the mempool
is initiating a normal recheck of a transaction.

``` swift
let type: CheckTxType
```
