# TorrentInfo

Torrent info.

``` swift
public struct TorrentInfo: Codable, Equatable 
```

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `name`

Torrent name.

``` swift
public let name: String
```

### `state`

Torrent state.

``` swift
public let state: TorrentState
```

### `hash`

Torrent hash.

``` swift
public let hash: String
```

### `category`

Category of the torrent.

``` swift
public let category: String
```

### `tags`

Comma-concatenated tag list of the torrent.

``` swift
public let tags: [String]
```

### `progress`

Torrent progress (percentage/100).

``` swift
public let progress: Float
```

### `addedDate`

Time (Unix Epoch) when the torrent was added to the client.

``` swift
public let addedDate: Date
```

### `completionDate`

Time (Unix Epoch) when the torrent completed.

``` swift
public let completionDate: Date
```

### `amountLeft`

Amount of data left to download in bytes.

``` swift
public let amountLeft: Int64
```

### `downloaded`

Amount of data downloaded in bytes.

``` swift
public let downloaded: Int64
```

### `uploaded`

Amount of data uploaded in bytes.

``` swift
public let uploaded: Int64
```

### `eta`

Torrent ETA in seconds.

``` swift
public let eta: Int
```

### `ratio`

Torrent share ratio. Max ratio value:​ 9999.

``` swift
public let ratio: Float
```

### `size`

Total size of files selected for download in bytes.

``` swift
public let size: Int64
```

### `totalSize`

Total size  of all file in this torrent (including unselected ones) in bytes.

``` swift
public let totalSize: Int64
```

### `uploadSpeed`

Torrent upload speed in bytes/s.

``` swift
public let uploadSpeed: Int64
```

### `downloadSpeed`

Torrent download speed in bytes/s.

``` swift
public let downloadSpeed: Int64
```
