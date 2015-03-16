# `torrent.getFiles`

Gets an array of the files associated with this torrent (ie. the files it represents).

## Parameters

This method takes a hex-encoded info hash for the torrent to get files for.

### Example request

```js
[ "c346a5e85815f36ff30893d3c5e3a472f4a65665" ]
```

## Returns

If the info hash is not found in the session, or if the torrent is in metadata mode (ie. we do not know what files it has) this method will return `null`. Otherwise, an array of the files is returned.

### Example response

```js
[
  {
    // The index of this files within the torrent
    "index": 0,

    // The path to this file relative to the torrents save path
    "path": "dir1/dir2/file.iso",

    // The number of bytes we have downloaded for this file (0 >= x <= "size")
    "progress": 10891,

    // The size of this file
    "size": 201480
  }
]
```