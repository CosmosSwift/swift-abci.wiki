# Header

``` swift
public struct Header: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(version:chainID:height:time:lastBlockID:lastCommitHash:dataHash:validatorsHash:nextValidatorsHash:consensusHash:appHash:lastResultsHash:evidenceHash:proposerAddress:)`

``` swift
public init(version: Version = Version(), chainID: String, height: Int64 = 0, time: Date, lastBlockID: BlockID = BlockID(), lastCommitHash: Data = Data(), dataHash: Data = Data(), validatorsHash: Data = Data(), nextValidatorsHash: Data = Data(), consensusHash: Data = Data(), appHash: Data = Data(), lastResultsHash: Data = Data(), evidenceHash: Data = Data(), proposerAddress: Data = Data())
```

## Properties

### `version`

``` swift
let version: Version
```

### `chainID`

``` swift
let chainID: String
```

### `height`

``` swift
var height: Int64
```

### `time`

``` swift
let time: Date
```

### `lastBlockID`

``` swift
let lastBlockID: BlockID
```

### `lastCommitHash`

``` swift
let lastCommitHash: Data
```

### `dataHash`

``` swift
let dataHash: Data
```

### `validatorsHash`

``` swift
let validatorsHash: Data
```

### `nextValidatorsHash`

``` swift
let nextValidatorsHash: Data
```

### `consensusHash`

``` swift
let consensusHash: Data
```

### `appHash`

``` swift
let appHash: Data
```

### `lastResultsHash`

``` swift
let lastResultsHash: Data
```

### `evidenceHash`

``` swift
let evidenceHash: Data
```

### `proposerAddress`

``` swift
let proposerAddress: Data
```
