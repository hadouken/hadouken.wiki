Hadouken comes with a built-in [JSONRPC](http://www.jsonrpc.org/specification) server to allow anyone with an access token to interact with it. To acquire an access token, see [[HTTP authentication]].

## Core methods
These methods are always available and are a part of the Hadouken core.

#### `config.getMany(string section)`
Returns a dictionary of key/values where the key starts with the specified `section`, eg. `bt.`.

#### `config.setMany(object items)`
Sets many key/values at the same time, each one specified by the key/value in the object.

#### `extensions.getAll`
Returns a list of objects each representing an available extension.

#### `extensions.disable(string extensionId)`
Disables the extension specified by `extensionId`.

#### `extensions.enable(string extensionId)`
Enables the extension specified by `extensionId`.

#### `logging.getEntries`
Returns a list of the log entries written since Hadouken started (*not* since installed).

#### `torrents.getAll`
Returns a list of all torrents in Hadouken.

#### `torrents.getByInfoHash(string infoHash)`
Returns the specific torrent identified by the provided `infoHash`.

#### `torrents.addFile(string base64EncodedTorrentFile, object parameters)`
Adds the provided torrent file to Hadouken with the specified parameters. To see which parameters are available, check [TorrentParameters.cs](https://github.com/hadouken/hadouken/blob/develop/src/Core/Hadouken.Core/Services/Models/TorrentParameters.cs).

#### `torrents.pause(string infoHash)`
Pauses the torrent specified by `infoHash`.

#### `torrents.resume(string infoHash)`
Resumes the torrent specified by `infoHash`.

#### `torrents.remove(string infoHash, bool removeData)`
Removes the torrent specified by `infoHash` and optionally removes any downloaded data as well.

#### `torrents.move(string infoHash, string destination, bool overwriteExisting)`
Moves the torrent specified by `infoHash` to the specified `destination`, optionally overwriting existing files.