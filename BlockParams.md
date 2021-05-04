# BlockParams

``` swift
public struct BlockParams: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(maxBytes:maxGas:)`

Initializes a instance of `BlockParams`

``` swift
public init(
        maxBytes: Int64 = 22_020_096,
        maxGas: Int64 = -1
    ) 
```

#### Parameters

  - maxBytes: Maximum size of a block, in bytes. Defaults to approximately 22 MB.
  - maxGas: Maximum sum of `GasWanted` in a proposed block. Defaults to -1.

## Properties

### `maxBytes`

Maximum size of a block, in bytes.

``` swift
public let maxBytes: Int64
```

Note: Must be greater than zero.

### `maxGas`

Maximum sum of `GasWanted` in a proposed block.

``` swift
public let maxGas: Int64
```

Note: Must be greater than or equal to -1. Blocks that violate `maxGas` may be committed if there are Byzantine proposers.
It's the application's responsibility to handle this when processing a block\!
