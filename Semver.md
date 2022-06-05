# Semver

``` swift
public struct Semver: Equatable, Comparable 
```

## Inheritance

`Comparable`, `Equatable`

## Initializers

### `init?(_:)`

``` swift
public init?(_ sematicVersion: String) 
```

### `init(_:_:_:)`

``` swift
public init(_ major: Int, _ minor: Int, _ patch: Int) 
```

## Operators

### `<`

``` swift
public static func <(lhs: Semver, rhs: Semver) -> Bool 
```
