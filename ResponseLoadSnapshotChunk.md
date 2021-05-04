# ResponseLoadSnapshotChunk

Used during state sync to retrieve snapshot chunks from peers.

``` swift
public struct ResponseLoadSnapshotChunk 
```

## Initializers

### `init(chunk:)`

Used during state sync to retrieve snapshot chunks from peers.

``` swift
public init(chunk: Data = Data()) 
```

#### Parameters

  - chunk: The binary chunk contents, in an arbitray format. Chunk messages cannot be larger than 16 MB including metadata, so 10 MB is a good starting point.

## Properties

### `chunk`

The binary chunk contents, in an arbitray format.
Chunk messages cannot be larger than 16 MB including metadata, so 10 MB is a good starting point.

``` swift
public let chunk: Data
```
