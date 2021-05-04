# RequestLoadSnapshotChunk

Used during state sync to retrieve snapshot chunks from peers.

``` swift
public struct RequestLoadSnapshotChunk 
```

## Initializers

### `init(height:format:chunk:)`

``` swift
public init(height: UInt64, format: UInt32, chunk: UInt32) 
```

## Properties

### `height`

The height of the snapshot the chunks belongs to.

``` swift
public let height: UInt64
```

### `format`

The application-specific format of the snapshot the chunk belongs to.

``` swift
public let format: UInt32
```

### `chunk`

The chunk index, starting from 0 for the initial chunk.

``` swift
public let chunk: UInt32
```
