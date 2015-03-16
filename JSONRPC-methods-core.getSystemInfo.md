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
  // The branch from which the code was built
  "branch": "develop",

  // The Git revision commitish
  "commitish": "2167185",

  // An object with various library versions
  "versions":
  {
    // The currently running version of Hadouken
    "hadouken": "5.0.0",

    // The libtorrent version
    "libtorrent": "1.0.3.0"
  }
}
```
