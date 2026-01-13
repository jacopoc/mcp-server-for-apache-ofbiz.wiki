# Brief overview of the key OAuth 2.0 roles

**Resource Owner**
The entity that owns the protected data. Usually the end user.

**Client**
The application that wants to access the resource on behalf of the resource owner.

**Authorization Server**
The server that authenticates the resource owner and issues access tokens to the client after successful authorization.

**Resource Server**
The server that hosts the protected resources (APIs). It validates access tokens and serves requests if the token is valid.

# Brief overview of the key roles in the context of our MCP platform

In the context of our MCP server, the key roles are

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
|MCP Server | Resource Server and Client (for token exchanges)|

# Conceptual model of Keycloak data setup
## Entities

**Client**
A Client represents an application or service that relies on Keycloak for authentication and authorization.
It defines how the application interacts with Keycloak (protocol, redirect URIs, credentials) and is the context in which client-specific roles and permissions are defined.
Client is a generalization of the entities **OAuth Resource** and **OAuth Client**.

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

OAuth Resource **definition** for a Role

User **participation** in a Role

Mapper **execution** within a Client Scope

Role **inclusion** within a Client Scope

Client Scope as a **context** for OAuth Client

# ER diagrams
## OAuth Resources
<img width="421" height="143" alt="OAuth_Resources" src="https://github.com/user-attachments/assets/11f96e07-20ac-4d41-a886-74523622a2d1" />

## OAuth Resource Owners
<img width="425" height="143" alt="OAuth_Resource_Owners" src="https://github.com/user-attachments/assets/1fd9a3b8-783f-40ea-b263-27bcc9a23e7b" />

## OAuth Clients
<img width="800" height="331" alt="OAuth_Clients" src="https://github.com/user-attachments/assets/82358884-ef2d-4033-aeec-9ebbe39bb5d1" />

## OAuth Clients and Resources Generalization
<img width="441" height="165" alt="OAuth_Clients_and_Resources_Generalization" src="https://github.com/user-attachments/assets/afaccc17-1256-42aa-98a2-26caf3aecb0c" />

## Complete diagram 
<img width="825" height="541" alt="Keycloak_ER_Complete" src="https://github.com/user-attachments/assets/0221037b-636d-4795-af33-04f8461aee93" />



