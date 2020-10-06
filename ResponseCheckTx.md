# ResponseCheckTx

``` swift
public class ResponseCheckTx: ResponseBase
```

## Inheritance

[`ResponseBase`](./ResponseBase)

## Properties

### `gasWanted`

``` swift
let gasWanted: Int64
```

### `gasUsed`

``` swift
let gasUsed: Int64
```

### `events`

``` swift
let events: [Event]
```

### `codespace`

``` swift
let codespace: String
```

## Methods

### `ok(gasWanted:gasUsed:events:codespace:data:log:)`

``` swift
public static func ok(gasWanted: Int64 = 0, gasUsed: Int64 = 0, events: [Event] = [], codespace: String = "", data: Data = Data(), log: String = "") -> ResponseCheckTx
```

### `error(_:gasWanted:gasUsed:events:codespace:data:log:)`

``` swift
public static func error(_ errno: Int, gasWanted: Int64 = 0, gasUsed: Int64 = 0, events: [Event] = [], codespace: String = "", data: Data = Data(), log: String = "") -> ResponseCheckTx
```
