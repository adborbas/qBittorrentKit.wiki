# TorrentGenericProperties

Torrent generic properties.

``` swift
public struct TorrentGenericProperties: Decodable 
```

## Inheritance

`Decodable`

## Properties

### `savePath`

Torrent save path.

``` swift
public let savePath: String
```

### `totalSize`

Torrent total size (bytes).

``` swift
public let totalSize: Int64
```

### `totalDownloaded`

Total data downloaded for torrent (bytes).

``` swift
public let totalDownloaded: Int64
```

### `totalUploaded`

Total data uploaded for torrent (bytes).

``` swift
public let totalUploaded: Int64
```

### `downloadSpeed`

Torrent download speed (bytes/second).

``` swift
public let downloadSpeed: Int64
```

### `downloadSpeedLimit`

Torrent download limit (bytes/s).

``` swift
public let downloadSpeedLimit: Int64
```

### `downloadSpeedAvg`

Torrent average download speed (bytes/second).

``` swift
public let downloadSpeedAvg: Int64
```

### `uploadSpeed`

Torrent upload speed (bytes/second).

``` swift
public let uploadSpeed: Int64
```

### `uploadSpeedLimit`

Torrent upload limit (bytes/s).

``` swift
public let uploadSpeedLimit: Int64
```

### `uploadSpeedAvg`

Torrent average upload speed (bytes/second).

``` swift
public let uploadSpeedAvg: Int64
```

### `eta`

Torrent ETA (seconds).

``` swift
public let eta: Int
```

### `seeds`

Number of seeds connected to.

``` swift
public let seeds: Int
```

### `seedsTotal`

Number of seeds in the swarm.

``` swift
public let seedsTotal: Int
```

### `peers`

Number of peers connected to.

``` swift
public let peers: Int
```

### `peersTotal`

Number of peers in the swarm.

``` swift
public let peersTotal: Int
```

### `comment`

Torrent comment.

``` swift
public let comment: String
```

### `timeElapsed`

Torrent elapsed time (seconds).

``` swift
public let timeElapsed: Int
```

### `shareRatio`

Torrent share ratio.

``` swift
public let shareRatio: Float
```

### `additionDate`

When this torrent was added (unix timestamp).

``` swift
public let additionDate: Int64
```

### `seedingTime`

Torrent elapsed time while complete (seconds).

``` swift
public let seedingTime: Int
```
