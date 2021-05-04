# EvidenceParams

``` swift
public struct EvidenceParams: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(maxAgeNumBlocks:maxAgeDuration:)`

``` swift
public init(
        maxAgeNumBlocks: Int64 = 100_000,
        maxAgeDuration: TimeInterval = 172_800 // 48h
    ) 
```

## Properties

### `maxAgeNumBlocks`

``` swift
public let maxAgeNumBlocks: Int64
```

### `maxAgeDuration`

``` swift
public let maxAgeDuration: TimeInterval
```
