# BlockID

``` swift
public class BlockID
```

## Initializers

### `init(_:_:)`

``` swift
public init(_ hash: Data, _ parts: PartSetHeader)
```

### `init(protobuf:)`

``` swift
convenience init(protobuf: Tendermint_Abci_Types_BlockID)
```

## Properties

### `hash`

``` swift
let hash: Data
```

### `parts`

``` swift
let parts: PartSetHeader
```
