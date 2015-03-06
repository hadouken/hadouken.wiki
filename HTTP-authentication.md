Hadouken comes with a self-hosted HTTP server which hosts the JSONRPC service. It supports different kinds of authentication, namely *Basic*, *Token* and (in the near future) *Client Certificates*.

## Basic

[Basic authentication](http://tools.ietf.org/html/rfc2617) is a wide-spread authentication mechanism relying on usernames and passwords. It is easy to use and supported on a wide range of devices and clients.

### Example configuration

```js
{
  "http":
  {
    "auth":
    {
      "enabled": true,
      "type": "basic",
      "basic":
      {
        "userName": "your username",
        "password": "top secret"
      }
    }
  }
}
```

## Token

Token authentication is almost the same as *Basic* authentication but is better suited when you want to integrate with third-party tools since you don't have to give up a username/password. The `Authorization` header should look like this,

```
Authorization: Token CHANGEME-cde7-4963-ad24-8ff4c3dd0edf
```

### Example configuration

```js
{
  "http":
  {
    "auth":
    {
      "enabled": true,
      "type": "token",
      "token": "CHANGEME-cde7-4963-ad24-8ff4c3dd0edf"
    }
  }
}
```