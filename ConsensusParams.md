# ConsensusParams

``` swift
public class ConsensusParams
```

## Initializers

### `init(_:_:_:)`

``` swift
public init(_ block: BlockParams, _ evidence: EvidenceParams, _ validator: ValidatorParams)
```

### `init(protobuf:)`

``` swift
convenience init(protobuf: Tendermint_Abci_Types_ConsensusParams)
```

## Properties

### `block`

``` swift
let block: BlockParams
```

### `evidence`

``` swift
let evidence: EvidenceParams
```

### `validator`

``` swift
let validator: ValidatorParams
```
