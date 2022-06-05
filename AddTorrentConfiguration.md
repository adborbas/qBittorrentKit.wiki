# AddTorrentConfiguration

Configuration for adding a new torrent.

``` swift
public struct AddTorrentConfiguration 
```

## Initializers

### `init(management:paused:sequentialDownload:firstLastPiecePrio:)`

``` swift
public init(management: Management = .manual(savePath: ""),
                paused: Bool = false,
                sequentialDownload: Bool = false,
                firstLastPiecePrio: Bool = false) 
```

## Properties

### `management`

Torrent Management.

``` swift
public let management: Management
```

### `paused`

Add torrents in the paused state.

``` swift
public let paused: Bool
```

### `sequentialDownload`

Enable sequential download

``` swift
public let sequentialDownload: Bool
```

### `firstLastPiecePrio`

Prioritize download first last piece

``` swift
public let firstLastPiecePrio: Bool
```
