# Header

``` swift
public class Header
```

## Initializers

### `init(_:_:_:_:_:_:_:_:_:_:_:_:_:_:_:_:)`

``` swift
init(_ version: Version, _ chainID: String, _ height: Int64, _ time: Date, _ numTxs: Int64, _ totalTxs: Int64, _ lastBlockID: BlockID, _ lastCommitHash: Data, _ dataHash: Data, _ validatorsHash: Data, _ nextValidatorsHash: Data, _ consensusHash: Data, _ appHash: Data, _ lastResultsHash: Data, _ evidenceHash: Data, _ proposerAddress: Data)
```

### `init(protobuf:)`

``` swift
convenience init(protobuf: Types_Header)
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
let height: Int64
```

### `time`

``` swift
let time: Date
```

### `numTxs`

``` swift
let numTxs: Int64
```

### `totalTxs`

``` swift
let totalTxs: Int64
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
