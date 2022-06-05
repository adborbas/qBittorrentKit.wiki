# AddTorrentConfiguration.Management

Torrent Management

``` swift
public enum Management 
```

## Enumeration Cases

### `auto`

Automatic torrent management with category.

``` swift
case auto(category: String)
```

### `manual`

Manual torrent management with save path.

``` swift
case manual(savePath: String)
```
