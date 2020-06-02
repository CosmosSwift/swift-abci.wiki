# ResponseQuery

``` swift
public class ResponseQuery: ResponseBase
```

## Inheritance

[`ResponseBase`](/ResponseBase)

## Initializers

### `init(_:_:_:_:_:_:_:_:)`

``` swift
private init(_ code: UInt32, _ index: Int64, _ key: Data, _ value: Data, _ proof: Proof, _ height: Int64, _ codespace: String, _ log: String)
```

## Properties

### `index`

``` swift
let index: Int64
```

### `key`

``` swift
var key: Data
```

### `value`

``` swift
let value: Data
```

### `proof`

``` swift
let proof: Proof
```

### `height`

``` swift
let height: Int64
```

### `codespace`

``` swift
let codespace: String
```

## Methods

### `ok(proof:index:key:value:height:codespace:log:)`

``` swift
public static func ok(proof: Proof, index: Int64 = 0, key: Data = Data(), value: Data = Data(), height: Int64 = 0, codespace: String = "", log: String = "") -> ResponseQuery
```

### `error(_:proof:index:key:value:height:codespace:log:)`

``` swift
public static func error(_ errno: Int, proof: Proof, index: Int64 = 0, key: Data = Data(), value: Data = Data(), height: Int64 = 0, codespace: String = "", log: String = "") -> ResponseQuery
```
