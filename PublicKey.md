# PublicKey

``` swift
public enum PublicKey
```

## Inheritance

`Equatable`

## Enumeration Cases

### `ed25519`

``` swift
case ed25519(: Data)
```

### `secp256K1`

``` swift
case secp256K1(: Data)
```

### `none`

``` swift
case none
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: PublicKey, rhs: PublicKey) -> Bool
```
