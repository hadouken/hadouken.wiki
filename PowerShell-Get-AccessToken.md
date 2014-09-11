The `Get-AccessToken` cmdlet retrieves an access token to simplify later API calls to Hadouken.

## Parameters
* `Url`, the URL to a running Hadouken instance. Could be local or remote.
* `UserName`, the username to authenticate as.
* `Password`, password for the user. This is a `SecureString`, use the `ConvertTo-SecureString` cmdlet to generate one or leave the parameter out to be prompted for it.

## Example usage
```
PS> $token = Get-AccessToken -Url http://localhost:7890 -UserName myuser
```