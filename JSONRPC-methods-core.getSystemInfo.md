# `core.getSystemInfo`

## Parameters

*This method takes no parameters, which means you should send an empty array.*

### Example request

```js
[]
```

## Returns

Information about Hadouken and the system it runs on. Currently, it mostly focuses on version information, such as Git hashes, etc.

### Example response

```js
{
  "branch": "develop",
  "commitish": "2167185",
  "versions": {
    "hadouken": "5.0.0",
    "libtorrent": "1.0.3.0"
  }
}
```
