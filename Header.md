# Header

``` swift
public struct Header: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(version:chainID:height:time:lastBlockID:lastCommitHash:dataHash:validatorsHash:nextValidatorsHash:consensusHash:appHash:lastResultsHash:evidenceHash:proposerAddress:)`

``` swift
public init(
        version: Version = Version(),
        chainID: String,
        height: Int64 = 0,
        time: Date,
        lastBlockID: BlockID = BlockID(),
        lastCommitHash: Data = Data(),
        dataHash: Data = Data(),
        validatorsHash: Data = Data(),
        nextValidatorsHash: Data = Data(),
        consensusHash: Data = Data(),
        appHash: Data = Data(),
        lastResultsHash: Data = Data(),
        evidenceHash: Data = Data(),
        proposerAddress: Data = Data()
    ) 
```

## Properties

### `version`

``` swift
public let version: Version
```

### `chainID`

``` swift
public let chainID: String
```

### `height`

``` swift
public var height: Int64
```

### `time`

``` swift
public let time: Date
```

### `lastBlockID`

``` swift
public let lastBlockID: BlockID
```

### `lastCommitHash`

``` swift
public let lastCommitHash: Data
```

### `dataHash`

``` swift
public let dataHash: Data
```

### `validatorsHash`

``` swift
public let validatorsHash: Data
```

### `nextValidatorsHash`

``` swift
public let nextValidatorsHash: Data
```

### `consensusHash`

``` swift
public let consensusHash: Data
```

### `appHash`

``` swift
public let appHash: Data
```

### `lastResultsHash`

``` swift
public let lastResultsHash: Data
```

### `evidenceHash`

``` swift
public let evidenceHash: Data
```

### `proposerAddress`

``` swift
public let proposerAddress: Data
```
