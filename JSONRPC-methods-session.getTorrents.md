# `session.getTorrents`

Gets an object hash of all torrents in the session.

## Parameters

*This method takes no parameters, which means you should send an empty array.*

### Example request

```js
[]
```

## Returns

An object hash with all torrents in the session. The key is the torrents hex-encoded info hash, and the value is another object hash with key/values of torrent properties.

### Example response

```js
{
  "c346a5e85815f36ff30893d3c5e3a472f4a65665": // <string>
  {
    "downloadRate": 0, // <number>, the download speed for this torrent
    "infoHash": "c346a5e85815f36ff30893d3c5e3a472f4a65665", // <string>, the torrents hex-encoded info hash
    "name": "debian-7.8.0-amd64-netinst.iso", // <string>, the name of the torrent
    "numPeers": 0, // <number>, the number of connected peers (non-seeders)
    "numSeeds": 0, // <number>, the number of connected seeds
    "progress": 1, // <number>, a floating point value between 0-1 representing the progress
    "savePath": "C:\\Downloads", // <string>, the save path
    "state": 5, // <number> the torrent state
    "totalSize": 232783872, // <number> the total torrents total size in bytes
    "uploadRate": 0 // <number> the upload speed for this torrent
  }
}
```