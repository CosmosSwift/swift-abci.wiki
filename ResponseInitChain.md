# ResponseInitChain

Initializes the chain.

``` swift
public struct ResponseInitChain 
```

This allows the app to decide if it wants to accept the initial validator set proposed by tendermint
(ie. in the genesis file), or if it wants to use a different one, perhaps computed based on some
application specific information in the genesis file.

NOTICE:

  - Called only once usually at genesis or when the block height is 0.

  - If `ResponseInitChain.validators` is empty, the initial validator set will be `RequestInitChain.validators`.

  - If `ResponseInitChainQuery.validators` is not empty, it will be the initial validator set regardless of what is in `RequestInitChain.validators`.

## Initializers

### `init(consensusParams:validators:)`

Initializes the chain.

``` swift
public init(
        consensusParams: ConsensusParams = ConsensusParams(),
        validators: [ValidatorUpdate] = []
    ) 
```

This allows the app to decide if it wants to accept the initial validator set proposed by tendermint
(ie. in the genesis file), or if it wants to use a different one, perhaps computed based on some
application specific information in the genesis file.

NOTICE:

  - Called only once usually at genesis or when the block height is 0.

  - If `ResponseInitChain.validators` is empty, the initial validator set will be `RequestInitChain.validators`.

  - If `ResponseInitChainQuery.validators` is not empty, it will be the initial validator set regardless of what is in `RequestInitChain.validators`.

#### Parameters

  - consensusParams: Initial consensus-critical parameters. This parameter is optional.
  - validators: Initial validator set. This parameter is optional.

## Properties

### `consensusParams`

Initial consensus-critical parameters.

``` swift
public let consensusParams: ConsensusParams
```

### `validators`

Initial validator set.

``` swift
public var validators: [ValidatorUpdate]
```
