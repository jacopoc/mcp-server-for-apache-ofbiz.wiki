# How to create a self-signed certificate

In order to create a self-signed certificate that can be trusted by your browser, first, create a configuration file named, e.g., `openssl.cnf`. An example of a minimal configuration file is shown below

```
[ req ]
default_bits       = 2048
prompt             = no
default_md         = sha256
distinguished_name = dn
x509_extensions    = v3_req

[ dn ]
CN = localhost

[ v3_req ]
subjectAltName = @alt_names
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth

[ alt_names ]
DNS.1 = localhost
IP.1  = 127.0.0.1
```
Then, run the command

```openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout server.key -out server.crt -config openssl.cnf```

The following two files will be generated:
* `server.key` that contains the private key 
*  `server.crt` that contains the certificate.

Add the paths to these two files to the MCP configuration file by setting the two configuration variables
* `TLS_KEY_PATH`
* `TLS_CERT_PATH`

# How to run Node.js applications to accept self-signed certificates

In order to run Node.js applications that accept self-signed certificates, use the setting `NODE_TLS_REJECT_UNAUTHORIZED=0` before the command `node` or `npx`. For instance, the MCP server and the Inspector can be run as follows, respectively:
* `NODE_TLS_REJECT_UNAUTHORIZED=0 node ./build/server.js path_to_configuration_folder path_to_tools_folder`
* `NODE_TLS_REJECT_UNAUTHORIZED=0 npx @modelcontextprotocol/inspector`

```
{
  "mcpServers": {
    "Apache OFBiz - Local (http)": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://localhost:3000/mcp"],
      "env": {
        "NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    }
  }
}
```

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
