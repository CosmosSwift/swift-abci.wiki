# ResponseListSnapshots

Used during state sync to discover available snapshots on peers.

``` swift
public struct ResponseListSnapshots 
```

## Initializers

### `init(snapshots:)`

Used during state sync to discover available snapshots on peers.

``` swift
public init(snapshots: [Snapshot] = []) 
```

#### Parameters

  - snapshots: List of local state snapshots.

## Properties

### `snapshots`

List of local state snapshots.

``` swift
public let snapshots: [Snapshot]
```
