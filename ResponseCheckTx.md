# ResponseCheckTx

Technically optional, since `CheckTx` is not involved in processing blocks.
The transactions may come from an external user or another node.
`CheckTx` need not execute the transaction in full, but rather a light-weight
yet stateful validation, like checking signatures and account balances,
but not running code in a virtual machine.
Transactions where `ResponseCheckTx.code` is not zero will be rejected.
They will not be broadcasted to other nodes or included in a proposal block.

``` swift
public struct ResponseCheckTx: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(code:data:log:info:gasWanted:gasUsed:events:codespace:)`

Technically optional, since `CheckTx` is not involved in processing blocks.
The transactions may come from an external user or another node.
`CheckTx` need not execute the transaction in full, but rather a light-weight
yet stateful validation, like checking signatures and account balances,
but not running code in a virtual machine.
Transactions where `ResponseCheckTx.code` is not zero will be rejected.
They will not be broadcasted to other nodes or included in a proposal block.

``` swift
public init(
        code: UInt32 = 0,
        data: Data = Data(),
        log: String = "",
        info: String = "",
        gasWanted: Int64 = 0,
        gasUsed: Int64 = 0,
        events: [Event] = [],
        codespace: String = ""
    ) 
```

#### Parameters

  - code: Response code. Code `0` expresses success, anything else expresses failure. Defaults to `0`.
  - data: Result bytes, if any. Defaults to an empty `Data` value.
  - log: The output of the application's logger. May be non-deterministic. Defaults to an empty string.
  - info: Additional information. May be non-deterministic. Defaults to an empty string.
  - gasWanted: Amount of gas required for the transaction. Defaults to `0`.
  - gasUsed: Amount of gas consumed by the transaction. Defaults to `0`.
  - events: Type and Key-Value events for indexing transactions (eg. by account). Defaults to an empty array.
  - codespace: Namespace for the `code`. Defaults to an empty string.

## Properties

### `code`

Response code. Code `0` expresses success, anything else expresses failure.

``` swift
public let code: UInt32
```

### `data`

Result bytes, if any.

``` swift
public let data: Data
```

### `log`

The output of the application's logger. May be non-deterministic.

``` swift
public let log: String
```

### `info`

Additional information. May be non-deterministic.

``` swift
public let info: String
```

### `gasWanted`

Amount of gas required for the transaction.

``` swift
public let gasWanted: Int64
```

### `gasUsed`

Amount of gas consumed by the transaction.

``` swift
public let gasUsed: Int64
```

### `events`

Type and Key-Value events for indexing transactions (eg. by account).

``` swift
public let events: [Event]
```

### `codespace`

Namespace for the `code`.

``` swift
public let codespace: String
```
