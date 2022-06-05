# TorrentState

Torrent state.

``` swift
public enum TorrentState: String, Codable, CaseIterable 
```

## Inheritance

`CaseIterable`, `Codable`, `String`

## Enumeration Cases

### `error`

Some error occurred, applies to paused torrents.

``` swift
case error
```

### `missingFiles`

Torrent data files is missing.

``` swift
case missingFiles
```

### `uploading`

Torrent is being seeded and data is being transferred.

``` swift
case uploading
```

### `pausedUP`

Torrent is paused and has finished downloading.

``` swift
case pausedUP
```

### `queuedUP`

Queuing is enabled and torrent is queued for upload.

``` swift
case queuedUP
```

### `stalledUP`

Torrent is being seeded, but no connection were made.

``` swift
case stalledUP
```

### `checkingUP`

Torrent has finished downloading and is being checked.

``` swift
case checkingUP
```

### `forcedUP`

Torrent is forced to uploading and ignore queue limit.

``` swift
case forcedUP
```

### `allocating`

Torrent is allocating disk space for download.

``` swift
case allocating
```

### `downloading`

Torrent is being downloaded and data is being transferred.

``` swift
case downloading
```

### `metaDL`

Torrent has just started downloading and is fetching metadata.

``` swift
case metaDL
```

### `pausedDL`

Torrent is paused and has NOT finished downloading.

``` swift
case pausedDL
```

### `queuedDL`

Queuing is enabled and torrent is queued for download.

``` swift
case queuedDL
```

### `stalledDL`

Torrent is being downloaded, but no connection were made.

``` swift
case stalledDL
```

### `checkingDL`

Same as checkingUP, but torrent has NOT finished downloading.

``` swift
case checkingDL
```

### `forcedDL`

Torrent is forced to downloading to ignore queue limit.

``` swift
case forcedDL
```

### `checkingResumeData`

Checking resume data on qBt startup.

``` swift
case checkingResumeData
```

### `moving`

Torrent is moving to another location.

``` swift
case moving
```

### `unknown`

Unknown status.

``` swift
case unknown
```
