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
var publicKey: PublicKey
```

### `power`

``` swift
var power: Int64
```

## Methods

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: ValidatorUpdate, rhs: ValidatorUpdate) -> Bool
```
