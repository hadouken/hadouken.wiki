Hadouken comes with a bunch of PowerShell Cmdlets. They can be installed from the same installer as Hadouken, and can be used to manage Hadouken from a remote computer.

*The Cmdlets are built for PowerShell 4.0.*

## Basic usage
All Cmdlets needs an *access token* to properly function. This token can be retrieved with the [[Get-AccessToken|PowerShell-Get-AccessToken]] Cmdlet.

### Retrieving an access token and listing torrents

```
PS> $token = Get-AccessToken -Url http://localhost:7890 -UserName myuser -Password mypassword
PS> Get-Torrents $token

Name                 Size
----                 ----
Torrent name         102400
```

## Cmdlets
* [[Add-Torrent|PowerShell-Add-Torrent]]
* [[Get-AccessToken|PowerShell-Get-AccessToken]]
* [[Get-Torrents|PowerShell-Get-Torrents]]