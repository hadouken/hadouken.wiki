# `torrent.pause`

Pauses one or more torrents in the session.

## Parameters

This method takes an array of one (or more) hex-encoded info hashes (strings). Each value represents a torrent to pause.

### Example request

```js
[
  "c346a5e85815f36ff30893d3c5e3a472f4a65665"
]
```

## Returns

*This method returns null on both success and failure.*

### Example response

```js
null
```