api.hdkn.net is the API for getting information about releases and plugins. This is the documentation for it.

 * [`GET /releases`](api.hdkn.net#list-releases), lists the latest releases of Hadouken.
 * [`GET /releases/{version}`](api.hdkn.net#release-details), details about the specified release.
 * [`GET /plugins`](api.hdkn.net#list-plugins), lists all plugins in the repository along with their latest release.
 * [`GET /plugins/{id}`](api.hdkn.net#plugin-details), details about the specified plugin, along with its latest releases.
 * [`GET /plugins/{id}/{version}`](api.hdkn.net#plugin-release-details), details about the specific plugin release.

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
  "changelog": "markdown text changelog",
}
```

***

##List plugins
Get a list of all plugins in the plugin repository.

###Example
`GET /plugins`

returns
```json
[
  {
    "id": "core.web",
    "version": "v1.2.3",
    "url": "https://url-to-plugin-package.com",
    "author": "Viktor Elofsson <name@domain.com>",
    "homepage": "http://www.vktr.se",
    "description": "Short description of the plugin",
  }
]
```

##Plugin details

Get details about a specific plugin in the plugin repository.

###Example
`GET /plugins/core.web`

returns
```json
{
  "id": "core.web",
  "author": "Viktor Elofsson <name@domain.com>",
  "homepage": "http://www.vktr.se",
  "description": "Short description of plugin.",
  "releases":
  [
    {
      "version": "v1.2.3",
      "url": "https://url-to-plugin-package.com"
    }
  ]
}
```

***

##Plugin release details
Get details about a specific plugin release.

###Example
`GET /plugins/core.web/v1.2.3`

returns
```json
{
  "id": "core.web",
  "date": 123456789,
  "version": "v1.2.3",
  "url": "https://url-to-plugin-package.com",
  "changelog": "Markdown changelog",
  "dependencies":
  [
    { "id": "core.config", "versions": "1.0" }
  ]
}
```