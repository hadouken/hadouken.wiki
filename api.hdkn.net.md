api.hdkn.net is the API for getting information about releases and plugins. This is the documentation for it.

 * `GET /releases`, lists the latest releases of Hadouken.
 * `GET /releases/{version}`, details about the specified release.
 * `GET /releases/{version}/download`, sends the release MSI as a byte stream.
 * `GET /plugins`, lists all plugins in the repository along with their latest release.
 * `GET /plugins/{id}`, details about the specified plugin, along with its latest releases.
 * `GET /plugins/{id}/{version}`, details about the specific plugin release.
 * `GET /plugins/{id}/{version}/download`, sends the plugin package as a byte stream.