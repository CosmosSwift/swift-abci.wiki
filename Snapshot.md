# Snapshot

Used for state sync snapshots.

``` swift
public struct Snapshot 
```

A snapshot is considered identical across nodes only if all fields are equal (including `metadata`).
Chunks may be retrieved from all nodes that have the same snapshot.

When sent across the network, a snapshot message can be at most 4 MB.

## Initializers

### `init(height:format:chunks:hash:metadata:)`

Used for state sync snapshots.

``` swift
public init(
        height: UInt64 = 0,
        format: UInt32 = 0,
        chunks: UInt32 = 0,
        hash: Data = Data(),
        metadata: Data = Data()
    ) 
```

A snapshot is considered identical across nodes only if all fields are equal (including `metadata`).
Chunks may be retrieved from all nodes that have the same snapshot.

When sent across the network, a snapshot message can be at most 4 MB.

#### Parameters

  - height: The height at which the snapshot was taken (after commit).
  - format: The application-specific snapshot format, allowing applications to version their snapshot data format and make backwards-incompatible changes. Tendermint does not interpret this.
  - chunks: The number of chunks in the snapshot. Must be at least 1 (even if empty).
  - hash: An arbitrary snapshot hash. Must be equal only for identical snapshots across nodes. Tendermint does not interpret the hash, it only compares them.
  - metadata: Arbitrary application metadata, for example chunk hashes or other verification data.

## Properties

### `height`

The height at which the snapshot was taken (after commit).

``` swift
public let height: UInt64
```

### `format`

The application-specific snapshot format, allowing applications to version their snapshot data format and make backwards-incompatible changes. Tendermint does not interpret this.

``` swift
public let format: UInt32
```

### `chunks`

The number of chunks in the snapshot. Must be at least 1 (even if empty).

``` swift
public let chunks: UInt32
```

### `hash`

An arbitrary snapshot hash. Must be equal only for identical snapshots across nodes. Tendermint does not interpret the hash, it only compares them.

``` swift
public let hash: Data
```

### `metadata`

Arbitrary application metadata, for example chunk hashes or other verification data.

``` swift
public let metadata: Data
```
