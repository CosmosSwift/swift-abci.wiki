# RequestInfo

``` swift
public struct RequestInfo
```

## Initializers

### `init(version:blockVersion:p2pVersion:)`

``` swift
public init(version: String, blockVersion: UInt64, p2pVersion: UInt64)
```

## Properties

### `version`

The Tendermint software semantic version.

``` swift
let version: String
```

### `blockVersion`

The Tendermint Block Protocol version.

``` swift
let blockVersion: UInt64
```

### `p2pVersion`

The Tendermint P2P Protocol version

``` swift
let p2pVersion: UInt64
```
