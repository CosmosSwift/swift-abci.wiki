# ValidatorUpdate

``` swift
public struct ValidatorUpdate
```

## Inheritance

`Comparable`, `Equatable`

## Initializers

### `init(publicKey:power:)`

``` swift
public init(publicKey: PublicKey, power: Int64)
```

## Properties

### `publicKey`

``` swift
let publicKey: PublicKey
```

### `power`

``` swift
let power: Int64
```

## Methods

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: ValidatorUpdate, rhs: ValidatorUpdate) -> Bool
```
