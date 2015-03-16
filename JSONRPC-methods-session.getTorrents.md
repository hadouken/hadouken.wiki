# `session.getTorrents`

Gets an object hash of torrents in the session.

## Parameters

To get a list of *all* torrents in the session, pass an empty array. To get a list of *some* torrents in the session, pass an array of the hex-encoded info hashes you want to have returned.

### Example request

This will only return the given torrent in the result.

```js
[ "c346a5e85815f36ff30893d3c5e3a472f4a65665" ]
```

While the following will return all torrents.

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
    // The name of the torrent
    "name": "debian-7.8.0-amd64-netinst.iso",

    // The torrents hex-encoded info hash
    "infoHash": "c346a5e85815f36ff30893d3c5e3a472f4a65665",

    // A floating point value between 0-1 representing the progress in its current state
    "progress": 1,

    // The save path
    "savePath": "C:\\Downloads",

    // The download speed (in bytes/s)
    "downloadRate": 0,

    // The upload speed (in bytes/s)
    "uploadRate": 0,

    // The number of bytes downloaded *this session*
    "downloadedBytes": 0,

    // The number of bytes downloaded *across all sessions*
    "downloadedBytesTotal": 0,

    // The number of bytes uploaded *this session*
    "uploadedBytes": 0,

    // The number of bytes uploaded *across all sessions*
    "uploadedBytesTotal": 0,

    // The number of connected peers (non-seeds)
    "numPeers": 13,

    // The number of connected seeds
    "numSeeds": 3,

    // The size of this torrent in bytes, or -1 if in metadata mode
    "totalSize": 232783872,

    // The torrents state (1=metadata,3=downloading,5=seeding)
    "state": 5,

    // True if the torrent is regarded as finished
    "isFinished": true,

    // True if the torrent is currently moving its storage (files)
    "isMovingStorage": false,

    // True if the torrent is currently paused
    "isPaused": false,

    // True if the torrent is seeding
    "isSeeding": true,

    // True if the torrent is set to download in sequential mode
    "isSequentialDownload": false,

    // The torrents queue position (for auto managed torrents), -1 if not available
    "queuePosition": 0
  }
}
```