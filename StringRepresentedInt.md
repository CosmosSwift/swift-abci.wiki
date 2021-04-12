# StringRepresentedInt

``` swift
public struct StringRepresentedInt<IntegerType: FixedWidthInteger>: Hashable, Equatable, Comparable
```

## Inheritance

`Codable`, `Comparable`, `CustomStringConvertible`, `Equatable`, `ExpressibleByIntegerLiteral`, `Hashable`

## Initializers

### `init(_:)`

``` swift
public init(_ int: IntegerType)
```

### `init?(string:)`

``` swift
public init?(string: String)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `description`

``` swift
var description: String
```

## Methods

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: StringRepresentedInt<IntegerType>, rhs: StringRepresentedInt<IntegerType>) -> Bool
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
