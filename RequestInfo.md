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
public let version: String
```

### `blockVersion`

The Tendermint Block Protocol version.

``` swift
public let blockVersion: UInt64
```

### `p2pVersion`

The Tendermint P2P Protocol version

``` swift
public let p2pVersion: UInt64
```
