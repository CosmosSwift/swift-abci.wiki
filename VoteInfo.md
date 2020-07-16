# VoteInfo

``` swift
public class VoteInfo
```

## Initializers

### `init(_:_:)`

``` swift
public init(_ validator: Validator, _ signedLastBlock: Bool)
```

### `init(protobuf:)`

``` swift
convenience init(protobuf: Tendermint_Abci_Types_VoteInfo)
```

## Properties

### `validator`

``` swift
let validator: Validator
```

### `signedLastBlock`

``` swift
let signedLastBlock: Bool
```
