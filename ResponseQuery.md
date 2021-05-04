# ResponseQuery

Queries data from the application at current or past height.

``` swift
public struct ResponseQuery<Payload: Codable>: Codable 
```

A Merkle proof may be returned with a self-describing `type` property to support many types of Merkle trees and encoding formats.

## Inheritance

`Codable`

## Initializers

### `init(code:log:info:index:key:value:proofOps:height:codespace:)`

Queries data from the application at current or past height.

``` swift
public init(
        code: UInt32 = 0,
        log: String = "",
        info: String = "",
        index: Int64 = 0,
        key: Data? = nil,
        value: Payload,
        proofOps: ProofOps = ProofOps(),
        height: Int64? = nil,
        codespace: String = ""
    ) 
```

A Merkle proof may be returned with a self-describing `type` property to support many types of Merkle trees and encoding formats.

#### Parameters

  - code: Response code. Code `0` expresses success, anything else expresses failure. Defaults to `0`.
  - log: The output of the application's logger. May be non-deterministic. Defaults to an empty string.
  - info: Additional information. May be non-deterministic. Defaults to an empty string.
  - index: The index of the key in the tree. Defaults to `0`.
  - key: The key of the matching data. Defaults to an empty `Data` value.
  - value: The value of the matching data. Defaults to an empty `Data` value.
  - proofOps: Serialized proof for the value data, if requested, to be verified against the `appHash` for the given `height`. This parameter is optional.
  - height: The block height from which data was derived. Note that this is the height of the block containing the application's Merkle root hash, which represents the state as it was after committing the block at `height - 1`. Defaults to `0`.
  - codespace: Namespace for the `code`. Defaults to an empty string.

## Properties

### `code`

Response code. Code `0` expresses success, anything else expresses failure.

``` swift
public var code: UInt32
```

### `log`

The output of the application's logger. May be non-deterministic.

``` swift
public var log: String
```

### `info`

Additional information. May be non-deterministic.

``` swift
public var info: String
```

### `index`

The index of the key in the tree.

``` swift
@StringBackedInt public var index: Int64
```

### `key`

The key of the matching data.

``` swift
public var key: Data?
```

### `value`

``` swift
public var value: Payload
```

### `proofOps`

Serialized proof for the value data, if requested, to be verified against the `appHash` for the given `height`.

``` swift
public var proofOps: ProofOps
```

### `height`

The block height from which data was derived. Note that this is the height of the block containing the application's Merkle root hash, which represents
the state as it was after committing the block at `height - 1`.

``` swift
@StringBackedInt public var height: Int64
```

### `codespace`

Namespace for the `code`.

``` swift
public var codespace: String
```

## Methods

### `mapPayload(_:)`

``` swift
public func mapPayload<T: Codable>(_ f: (Payload) throws -> T) rethrows -> ResponseQuery<T> 
```
