api.hdkn.net is the API for getting information about releases and plugins. This is the documentation for it.

 * [`GET /releases`](api.hdkn.net#list-releases), lists the latest releases of Hadouken.
 * `GET /releases/{version}`, details about the specified release.
 * `GET /plugins`, lists all plugins in the repository along with their latest release.
 * `GET /plugins/{id}`, details about the specified plugin, along with its latest releases.
 * `GET /plugins/{id}/{version}`, details about the specific plugin release.

***

###List releases
Retrieve a list of the latest releases. Will show a maximum of ten releases.

#### Example
`GET /releases`

returns
```json
[
  {
    "id": "v1.2.3",
    "date": 1384271864,
    "url": "https://link-to-msi-package.com"
  }
]
```

***

###Release details
Get details about a specific release, such as a list of changes and release notes (if any).

####Example
`GET /releases/v1.2.3`

returns
```json
{
  "id": "v1.2.3",
  "date": 1384271864,
  "url": "https://link-to-msi-package.com",
  "changes": "markdown text changelog",
  "notes": "markdown text with release notes"
}
```