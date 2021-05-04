# ResponseOfferSnapshot.Result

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

Snapshot accepted, apply chunks.

``` swift
case accept
```

### `abort`

Abort all snapshot restoration.

``` swift
case abort
```

### `reject`

Reject this specific snapshot, try others.

``` swift
case reject
```

### `rejectFormat`

Reject all snapshots of this `format`, try others.

``` swift
case rejectFormat
```

### `rejectSender`

Reject all snapshots from the sender(s), try others.

``` swift
case rejectSender
```
