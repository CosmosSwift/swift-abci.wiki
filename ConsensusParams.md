# ConsensusParams

``` swift
public struct ConsensusParams: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(block:evidence:validator:)`

``` swift
public init(
        block: BlockParams = BlockParams(),
        evidence: EvidenceParams = EvidenceParams(),
        validator: ValidatorParams = ValidatorParams()
    ) 
```

## Properties

### `block`

``` swift
public let block: BlockParams
```

### `evidence`

``` swift
public let evidence: EvidenceParams
```

### `validator`

``` swift
public let validator: ValidatorParams
```
