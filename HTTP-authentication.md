Hadouken comes with a self-hosted HTTP server which hosts both the web interface as well as a JSONRPC server. To make authenticated requests you must acquire an access token.

## Acquiring an access token
To get a token, simply `POST` a valid username and password to `/auth/login`. *You must also send a User Agent header*.

### Example request
```javascript
{
    "UserName": "<username>",
    "Password": "<password>"
}
```

### Example response
```javascript
{
   "token": "<access token>"
}
```

## Making authenticated requests
To make authenticated requests with the acquired token, send it in the `Authorization` header, such as

```
Authorization: Token <access token>
```