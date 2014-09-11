The `Add-Torrent` cmdlet adds a torrent to Hadouken. The path is local to the computer running PowerShell, which means you can add torrents to a remote Hadouken instance.

## Parameters
* `Token`, the access token to use. See [[Get-AccessToken|PowerShell-Get-AccessToken]].
* `Path`, the path to a torrent file.

## Example usage
```
PS> $token = Get-AccessToken
PS> Add-Torrent $token -Path C:\Path\To\TorrentFile.torrent
```