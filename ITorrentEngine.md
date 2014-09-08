The `ITorrentEngine` is a read-only interface for getting one or more torrents. It is registered as a singleton.

## Methods

### `IEnumerable<ITorrent> GetAll()`
Returns a list of all registered torrents for this `ITorrentEngine` instance.

### `ITorrent GetByInfoHash(string infoHash)`
Returns a single torrent based on its InfoHash property, or null if the info hash was not found.

## See also
* [[BitTorrent/ITorrent|ITorrent]]