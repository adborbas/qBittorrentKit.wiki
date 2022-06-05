# qBittorrentWebAPI

``` swift
public class qBittorrentWebAPI: qBittorrentService 
```

## Inheritance

[`qBittorrentService`](./qBittorrentService)

## Initializers

### `init(scheme:host:port:authentication:)`

``` swift
public init(
        scheme: Scheme,
        host: String,
        port: Int = qBittorrentWebAPI.defaultPort,
        authentication: Authentication) 
```

## Properties

### `defaultPort`

``` swift
public static let defaultPort = 24560
```

## Methods

### `torrents(hash:)`

``` swift
public func torrents(hash: String?) -> AnyPublisher<[TorrentInfo], qBittorrentWebAPIError> 
```

### `addTorrent(torrentFile:configuration:)`

``` swift
public func addTorrent(torrentFile: URL, configuration: AddTorrentConfiguration?) -> AnyPublisher<String, qBittorrentWebAPIError> 
```

### `deleteTorrent(hash:deleteFiles:)`

``` swift
public func deleteTorrent(hash: String, deleteFiles: Bool) -> AnyPublisher<String, qBittorrentWebAPIError> 
```

### `categories()`

``` swift
public func categories() -> AnyPublisher<[TorrentCategory], qBittorrentWebAPIError> 
```

### `appPreferences()`

``` swift
public func appPreferences() -> AnyPublisher<AppPreferences, qBittorrentWebAPIError> 
```

### `torrentGenericProperties(hash:)`

``` swift
public func torrentGenericProperties(hash: String) -> AnyPublisher<TorrentGenericProperties, qBittorrentWebAPIError> 
```

### `torrentContent(hash:)`

``` swift
public func torrentContent(hash: String) -> AnyPublisher<[TorrentContent], qBittorrentWebAPIError> 
```

### `setFilePriority(hash:files:priority:)`

``` swift
public func setFilePriority(hash: String, files: Set<Int>, priority: TorrentContent.Priority) ->  AnyPublisher<String, qBittorrentWebAPIError> 
```

### `webAPIVersion()`

``` swift
public func webAPIVersion() -> AnyPublisher<Semver, qBittorrentWebAPIError> 
```
