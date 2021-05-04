# RequestBeginBlock

``` swift
public struct RequestBeginBlock 
```

## Initializers

### `init(hash:header:lastCommitInfo:byzantineValidators:)`

``` swift
public init(hash: Data, header: Header, lastCommitInfo: LastCommitInfo, byzantineValidators: [Evidence]) 
```

## Properties

### `hash`

The block's hash. This can be derived from the block header.

``` swift
public let hash: Data
```

### `header`

The block header.

``` swift
public let header: Header
```

### `lastCommitInfo`

Info about the last commit, including the round, and the list of validators a
and which ones signed the last block.

``` swift
public let lastCommitInfo: LastCommitInfo
```

### `byzantineValidators`

List of evidence of validators that acted maliciously.

``` swift
public let byzantineValidators: [Evidence]
```
