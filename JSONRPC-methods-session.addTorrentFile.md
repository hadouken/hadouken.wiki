# `session.addTorrentFile`

Adds a `.torrent` to the session with the specified parameters (save path, rate limits, etc).

## Parameters

The method takes two parameters, the first is a base64 encoded string of the `.torrent` file and the second is an object with additional parameters, such as save path.

### Example request

```js
[
  // Base64 encoded data
  "...",
  {
    // The optional save path for this torrent
    "savePath": "C:\\Downloads"
  }
]
```

## Returns

A hex-encoded info hash for the torrent that was just added.

### Example response

```js
"c346a5e85815f36ff30893d3c5e3a472f4a65665"
```
