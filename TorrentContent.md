# TorrentContent

``` swift
public struct TorrentContent: Decodable 
```

## Inheritance

`Decodable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `name`

File name (including relative path).

``` swift
public let name: String
```

### `index`

File index.

``` swift
public let index: Int
```

### `size`

File size (bytes).

``` swift
public let size: Int64
```

### `isSeed`

True if file is seeding/complete.

``` swift
public let isSeed: Bool
```

### `progress`

File progress (percentage/100).

``` swift
public let progress: Float
```

### `priority`

File priority.

``` swift
public let priority: Priority
```

### `availability`

Percentage of file pieces currently available (percentage/100).

``` swift
public let availability: Float
```

### `pieceRange`

The first number is the starting piece index and the second number is the ending piece index (inclusive).

``` swift
public let pieceRange: [Int]
```
