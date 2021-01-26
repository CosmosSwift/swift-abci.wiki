# RequestInitChain

``` swift
public struct RequestInitChain
```

## Properties

### `time`

Genesis time.

``` swift
let time: Date
```

### `chainId`

ID of the blockchain.

``` swift
let chainId: String
```

### `consensusParams`

Initial consensus-critical parameters.

``` swift
let consensusParams: ConsensusParams
```

### `validators`

Initial genesis validators, sorted by voting power.

``` swift
let validators: [ValidatorUpdate]
```

### `appStateBytes`

Serialized initial application state.

``` swift
let appStateBytes: Data
```
