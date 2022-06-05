# AppPreferences

Application preferences.

``` swift
public struct AppPreferences: Codable 
```

## Inheritance

`Codable`

## Properties

### `isAutoTorrentManagementEnabled`

`true` if Automatic Torrent Management is enabled by default.

``` swift
public let isAutoTorrentManagementEnabled: Bool
```

### `isStartPausedEnabled`

`true` if torrents should be added in a Paused state

``` swift
public let isStartPausedEnabled: Bool
```

### `defaultSavePath`

Default save path for torrents, separated by slashes.

``` swift
public let defaultSavePath: String
```
