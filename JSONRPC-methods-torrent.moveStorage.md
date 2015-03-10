# `torrent.moveStorage`

Moves the file storage for a torrent. Note that the storage is moved asynchronously, and that while this method may return true, the storage may fail to move due to a variety of reasons.

To know whether a torrent was successfully moved, listen for the `torrent.moved` event in the event stream.

## Parameters

This method takes a hex-encoded info hash and a new save path for the torrent to move.

### Example request

```js
[
  "c346a5e85815f36ff30893d3c5e3a472f4a65665",
  "C:/My/New/Save Path"
]
```

## Returns

`true` if the storage was moved, otherwise `false`.

### Example response

```js
true
```