# How to create a self-signed certificate

# How to run Node.js applications to accept self-signed certificates

# How to trust the certificate in order to test from the browser
This is useful when you want to connect to the MCP server running on TLS with self-signed certificate using the Inspector.

The recommended way to force the browser accept the self-signed certificate is to add it to the OS trust store.
## Option 1
Create a self-signed certificate with proper SANs.
Must include subjectAltName, e.g.:
```
DNS:localhost
IP:127.0.0.1
```
Import the certificate into the OS trust store: macOS: Keychain Access → System → Always Trust

Restart Chrome
## Option 2
Execute:

`mkcert localhost 127.0.0.1 ::1`

then configure the server with the generated cert/key.
