# ResponseCommit

``` swift
public class ResponseCommit: ResponseBase
```

## Inheritance

[`ResponseBase`](./ResponseBase)

## Methods

### `ok(data:log:)`

``` swift
public static func ok(data: Data = Data(), log: String = "") -> ResponseCommit
```

### `error(_:data:log:)`

``` swift
public static func error(_ errno: Int, data: Data = Data(), log: String = "") -> ResponseCommit
```
