# ResponseApplySnapshotChunk.Result

``` swift
public enum Result 
```

## Enumeration Cases

### `unknown`

Unknown result, abort all snapshot restoration.

``` swift
case unknown
```

### `accept`

The chunk was accepted.

``` swift
case accept
```

### `abort`

Abort snapshot restoration, and don't try any other snapshots.

``` swift
case abort
```

### `retry`

Reapply this chunk, combine with `refetchChunks` and `rejectSenders` as appropriate.

``` swift
case retry
```

### `retrySnapshot`

Restart this snapshot from `OfferSnapshot`, reusing chunks unless instructed otherwise.

``` swift
case retrySnapshot
```

### `rejectSnapshot`

Reject this snapshot, try a different one.

``` swift
case rejectSnapshot
```
