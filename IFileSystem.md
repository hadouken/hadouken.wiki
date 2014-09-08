The `IFileSystem` is a file system abstraction that should be preferred over anything file/directory related in the `System.IO` namespace. Mostly to ease the writing of unit tests.

## Methods

### `IFile GetFile(FilePath path)`
Returns a `IFile` instance representing the given `path`. The path doesn't have to exist.

### `IDirectory GetDirectory(DirectoryPath path)`
Returns a `IDirectory` instance representing the given `path`. The path doesn't have to exist.

## See also
* [[IO/IFile|IFile]]
* [[IO/IDirectory|IDirectory]] 