# Brief overview of the key OAuth 2.0 roles

**Resource Owner**
The entity that owns the protected data. Usually the end user.

**Client**
The application that wants to access the resource on behalf of the resource owner.

**Authorization Server**
The server that authenticates the resource owner and issues access tokens to the client after successful authorization.

**Resource Server**
The server that hosts the protected resources (APIs). It validates access tokens and serves requests if the token is valid.

# Brief overview of the key roles in the context of the MCP server

**AI Application**
An application powered by AI (with access to LLMs).

**Downstream API Server**
The downstream server that provides the APIs. For example, Apache OFBiz.

**Downstream API User**
The end user of the AI Application and of the Downstream API Server.

**Authorization Server**
The server that provides Identity and Access Management (IAM) for the users of the AI Application and of the Downstream API Server.

**MCP Server**
The middleware that bridges the AI Application to the Downstream API Server.

# Mapping between MCP roles and OAuth roles

|MCP Roles | OAuth Roles|
|----------|------------|
|Downstream API Server | Resource Server|
|Downstream API User | Resource Owner|
|AI Application | Client|
|Authorization Server | Authorization Server|
|MCP Server | Resource Server <br/> Client (for token exchanges)|

# Conceptual model of Keycloak data setup
## Entities

**Client**
A Client represents an application or service that relies on Keycloak for authentication and authorization.
It defines how the application interacts with Keycloak (protocol, redirect URIs, credentials) and is the context in which client-specific roles and permissions are defined.
Client is a generalization of the entities **OAuth Resource Server** and **OAuth Client**.

**Client Scope**
A Client Scope represents a reusable set of configuration elements that can be applied to one or more Clients.
It defines which claims, roles, and protocol mappings are added to tokens issued for a client, enabling consistent authorization and token content across applications.

**Role**
A Role represents a named authorization concept that expresses permissions or responsibilities within a Client or at realm level.
Roles can be assigned to Users directly or indirectly and are used to control access to protected resources.

**User**
A User represents an identity managed by Keycloak that can authenticate and interact with Clients.
A User may be assigned roles and attributes that determine what actions they are allowed to perform within applications.

**Mapper**
A Mapper represents a configuration element that transforms or maps user data, roles, or other information into protocol-specific claims included in tokens.
Mappers are executed in the context of Clients or Client Scopes to control how identity and authorization data are exposed to applications.

## Relationships

OAuth Resource Server **definition** for a Role

User **participation** in a Role

Mapper **execution** within a Client Scope

Role **inclusion** within a Client Scope

Client Scope as a **context** for OAuth Client

## ER diagrams
### OAuth Resource Servers
<img width="421" height="143" alt="OAuth_Resource_Servers" src="https://github.com/user-attachments/assets/e8560876-dd54-4246-8379-fa612d57749a" />

### OAuth Resource Owners
<img width="425" height="143" alt="OAuth_Resource_Owners" src="https://github.com/user-attachments/assets/06511675-2c97-4719-b64b-d6e726bb3811" />

### OAuth Clients
<img width="800" height="331" alt="OAuth_Clients" src="https://github.com/user-attachments/assets/0413c15d-3378-4bb2-a178-a4d9407d78ae" />

### OAuth Clients and Resource Servers Generalization
<img width="441" height="165" alt="OAuth_Clients_and_Resources_Generalization" src="https://github.com/user-attachments/assets/90b6f85b-f8ad-4f75-94ab-95ddc37106fb" />

### Complete diagram 
<img width="825" height="541" alt="Keycloak_ER_Complete" src="https://github.com/user-attachments/assets/f2e34e96-27f4-4b45-bff7-6647efde1167" />

# Checklist for a complete Keycloak configuration

## Basic OAuth Setup
* In Keycloak:
  * Create a new realm  (e.g., OFBiz) and switch to it.
  * Create a new Client for the MCP Server. Note down the client ID (e.g., mcp-server), as you will need to set the MCP server’s MCP_SERVER_CLIENT_ID configuration parameter to this value. This value will be set as the aud claim in the access token and verified by the MCP server.
    * Define a role in it (e.g., mcp-server-role) to complete the configuration of the MCP Server as an OAuth Resource Server.
  * Create a new Client Scope (e.g., "mcp:call-tools") that provides the context to MCP Clients (such as the ones in MCP Inspector, mcp-remote, Claude, etc...).
    * Enable the flag "Display on consent screen" (optional).
    * Enable the flag "Include in token scope".
    * Set the type to "Default".
    * Configure a new mapper of type "Audience Resolve" (make sure the flag "Add to access token" is enabled).
    * In the Scope tab, assign as a client role, the role defined by the MCP Server's Client (as OAuth Resource Server).
  * In order to allow Dynamic Client Registration (DCR), go to Clients > Client registration and
    * delete the Trusted Host policy if you wish to allow DCR from all host clients,
    * edit the Allowed Registration Web Origin policy to allow DCR from browser-based clients by Origin (or set it to * to allow all Origins). For example, this is required for DCR by the MCP Inspector.
* In the MCP server’s config.json:
  * Set the MCP_SERVER_BASE_URL parameter to match the URL of the MCP server (e.g., http://localhost:3000/mcp).
  * Set the AUTHZ_SERVER_BASE_URL parameter to match the URL of the Keycloak realm (e.g. http://localhost:8081/realms/OFBiz if Keycloak runs locally on http port 8081).
  * Set the MCP_SERVER_CLIENT_ID parameter to the Keycloak MCP client id (e.g., mcp-server).

## For Token Exchanges
* Create a new Client for the Downstream API Server. Note down the client id (e.g. apache-ofbiz-api) because you must set the BACKEND_API_AUDIENCE configuration parameter with this value (this value will be set as the "aud" claim in the access token for the Downstream API Server that will verify it).
  * There is no need to set any Authentication flow for this client as it represents only an OAuth Resource Server.
  * Define a role in it (e.g. apache-ofbiz-api-role) to complete the configuration of the Downstream API Server as an OAuth Resource Server.
* Configure the Downstream API Server to use Keycloak for token verification. In case of Apache OFBiz as the Downstream API Server, add to the Apache OFBiz's security.properties configuration file the following settings:
  * security.token.issuer equal to the value set in AUTHZ_SERVER_BASE_URL (e.g., security.token.issuer=http://localhost:8081/realms/OFBiz)
  * security.token.audience equal to the value set in BACKEND_API_AUDIENCE (e.g., security.token.audience=apache-ofbiz-api)
* Create a new Client Scope (e.g. "ofbiz:use-api") that provides the context to the MCP Server as an OAuth Client for token exchanges
  * You can leave the type as None
  * Make sure that the flag "Include in token scope" is enabled; in this way the Client Scope Name (e.g. "ofbiz:use-api") will be set as a scope in the token; you must set this value in the TOKEN_EXCHANGE_SCOPE parameter setting
  * In the Scope tab, assign as a client role, the role defined by the Downstream API Server's Client (as OAuth Resource Server)
  * Configure the required mappers to be executed so that the exchanged access token contains all claims needed for validation by the Downstream API Server
    * the mapper "audience resolve" is required to add, in the "aud" claim of the token, the Client id of the Downstream API Server
    * you can add mappers of type "User Attribute" to map custom user attributes to token claims as required by the Downstream API Server (e.g. for Apache OFBiz, User Attribute: username ; Token Claim Name: userLoginId)
* Edit the Client of the MCP Server (e.g. mcp-server) to configure the settings needed to act as an OAuth Client capable of requesting token exchanges
  * Enable the "Client authentication" flag to set the confidential access for the client (this is required to enable the the Standard Token Exchange)
  * Under "Authentication flow", select "Standard Token Exchange"
  * Under the "Credentials" tab, generate a Client Secret and set in the MCP_SERVER_CLIENT_SECRET parameter
  * Under the "Client scopes" tab, add as "Optional" the newly created Client Scope (e.g. "ofbiz:use-api") that provides the context to the MCP Server as an OAuth Client for token exchanges

## User creation
* Create user(s)
  * Set credentials.
  * Under Role Mapping, assign to the user all Client Roles defined by the Clients that represent OAuth Resource Servers (e.g. mcp-server-role and, in case of token exchange, apache-ofbiz-api-role).

## Realm and Miscellaneous Settings
* Go to Realm settings > User profile
  * Fine tune the information that users must provide
* Go to Realm settings > Sessions
  * Set the duration of SSO Sessions (for refresh tokens)
  * Set the duration of Offline Sessions (for offline access refresh tokens)
* Go to Realm settings > Tokens
  * Set the Access Token Lifespan (for access tokens)
* Go to Clients and select the Client that represents the MCP Server, then select Advanced
  * Set the Access Token Lifespan (for exchanged refresh tokens)
