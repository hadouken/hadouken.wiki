Hadouken (starting with v4.5.3) comes with a WebSocket server which pushes messages/events to connected clients. You can connect to the WebSocket at `http://<host>:<port>/events?token=<your api token>`.

The data comes in JSON format and looks like this,

```javascript
{
  "type": "torrent.added",
  "torrent.added": <torrent information>
}
```

It supports the following events,

### Torrent added

```javascript
{
  "type": "torrent.added",
  "torrent.added": <torrent information>
}
```

### Torrent removed

```javascript
{
  "type": "torrent.removed",
  "torrent.removed": <info hash>
}
```

### Torrent completed

```javascript
{
  "type": "torrent.completed",
  "torrent.completed": <torrent information>
}
```