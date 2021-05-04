# IntToStringCoder

``` swift
public struct IntToStringCoder<Value: FixedWidthInteger & Codable>: StaticCoder 
```

## Inheritance

`StaticCoder`

## Methods

### `decode(from:)`

``` swift
public static func decode(from decoder: Decoder) throws -> Value 
```

### `encode(value:to:)`

``` swift
public static func encode(value: Value, to encoder: Encoder) throws 
```
