# RequestBeginBlock

``` swift
public struct RequestBeginBlock
```

## Properties

### `hash`

The block's hash. This can be derived from the block header.

``` swift
let hash: Data
```

### `header`

The block header.

``` swift
let header: Header
```

### `lastCommitInfo`

Info about the last commit, including the round, and the list of validators a
and which ones signed the last block.

``` swift
let lastCommitInfo: LastCommitInfo
```

### `byzantineValidators`

List of evidence of validators that acted maliciously.

``` swift
let byzantineValidators: [Evidence]
```
