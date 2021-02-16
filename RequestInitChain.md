# RequestInitChain

``` swift
public struct RequestInitChain
```

## Initializers

### `init(time:chainID:consensusParams:validators:appStateBytes:)`

``` swift
public init(time: Date, chainID: String, consensusParams: ConsensusParams, validators: [ValidatorUpdate], appStateBytes: Data)
```

## Properties

### `time`

Genesis time.

``` swift
let time: Date
```

### `chainID`

ID of the blockchain.

``` swift
let chainID: String
```

### `consensusParams`

Initial consensus-critical parameters.

``` swift
let consensusParams: ConsensusParams
```

### `validators`

Initial genesis validators, sorted by voting power.

``` swift
var validators: [ValidatorUpdate]
```

### `appStateBytes`

Serialized initial application state.

``` swift
let appStateBytes: Data
```
