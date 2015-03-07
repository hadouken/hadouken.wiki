Hadouken supports HTTPS via Poco/OpenSSL.

### Example configuration

```js
{
  "http":
  {
    "ssl":
    {
      "enabled": true
    }
  },

  "openSSL":
  {
    "server":
    {
      "privateKeyFile": "any.pem",
      "caConfig": "rootcert.pem",
      "verificationMode": "relaxed",
      "loadDefaultCAFile": true,
      "cipherList": "ALL:!ADH:!LOW:!EXP:!MD5:@STRENGTH",
      "privateKeyPassphraseHandler":
      {
        "name": "KeyFileHandler",
        "options":
        {
          "password": "secret"
        }
      },
      "invalidCertificateHandler":
      {
        "name": "AcceptCertificateHandler"
      }
    }
  }
}
```