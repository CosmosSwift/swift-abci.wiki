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
public let time: Date
```

### `chainID`

ID of the blockchain.

``` swift
public let chainID: String
```

### `consensusParams`

Initial consensus-critical parameters.

``` swift
public let consensusParams: ConsensusParams
```

### `validators`

Initial genesis validators, sorted by voting power.

``` swift
public var validators: [ValidatorUpdate]
```

### `appStateBytes`

Serialized initial application state.

``` swift
public let appStateBytes: Data
```
