Hadouken comes with a built-in [JSONRPC](http://www.jsonrpc.org/specification) server to allow authenticated users to control almost every aspect of it. To learn more about JSONRPC, please read the specification. Examples requests and responses do not include the JSONRPC metadata, they only show request and response data.

## Core

* [[core.getSystemInfo|JSONRPC-methods-core.getSystemInfo]]

## Session

* [[session.addTorrentFile|JSONRPC-methods-session.addTorrentFile]]
* `session.addTorrentUri`
* `session.getProxy`
* `session.getStatus`
* [[session.getTorrents|JSONRPC-methods-session.getTorrents]]
* `session.removeTorrent`
* `session.setProxy`

## Torrent

* [[torrent.getFiles|JSONRPC-methods-torrent.getFiles]]
* `torrent.getPeers`
* [[torrent.moveStorage|JSONRPC-methods-torrent.moveStorage]]
* [[torrent.pause|JSONRPC-methods-torrent.pause]]
* `torrent.resume`
