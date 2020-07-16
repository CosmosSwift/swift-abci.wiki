# Evidence

``` swift
public class Evidence
```

## Initializers

### `init(_:_:_:_:_:)`

``` swift
public init(_ type: String, _ validator: Validator, _ height: Int64, _ time: Date, _ totalVotingPower: Int64)
```

### `init(protobuf:)`

``` swift
convenience init(protobuf: Tendermint_Abci_Types_Evidence)
```

## Properties

### `type`

``` swift
let type: String
```

### `validator`

``` swift
let validator: Validator
```

### `height`

``` swift
let height: Int64
```

### `time`

``` swift
let time: Date
```

### `totalVotingPower`

``` swift
let totalVotingPower: Int64
```
