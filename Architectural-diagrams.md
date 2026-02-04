This page contains architectural diagrams as specified by the [C4](https://c4model.com/) model.

The C4 model is a framework for visualizing the architecture of software systems in a clear and structured way. It provides a hierarchical set of diagrams that describe a system at multiple levels of abstraction, making it easier for both technical and non-technical stakeholders to understand. The model focuses on four levels:
* Context Diagram – Shows the system’s interactions with users, external systems, and the environment.
* Container Diagram – Breaks the system into containers (applications, services, databases), highlighting responsibilities and technology choices.
* Component Diagram – Details the internal components of each container and how they collaborate.
* Code (or Class) Diagram – Provides a detailed view of the implementation, showing classes, interfaces, and relationships.

It also supports dynamic (communication) diagrams to illustrate how elements interact at runtime, helping teams understand both structure and behavior clearly.

For this project, the following diagrams are provided in this page:
* three system context diagrams
  * [architecture for a system setup with open access to the MCP server](#setup-with-no-authorization-for-mcp-server-access)
  * [architecture for a system setup with restricted access to the MCP server](#setup-with-authorization-for-mcp-server-access)
  * [architecture for a system setup with restricted access to the MCP server and to the Downstream API](#setup-with-authorization-for-mcp-server-access-and-token-exchange-for-downstream-api-access)
* seven container diagrams
  * one [container diagram of the MCP server](#container-diagram-of-the-mcp-server)
  * two [container diagrams of Claude Desktop](#container-diagrams-for-claude-desktop), one for open access to the MCP server and one for restricted access to the MCP server 
  * four container diagrams of the MCP Inspector, two for [Direct mode](#mcp-inspector-in-direct-mode) (open and restricted access), and two for [Proxy mode](#mcp-inspector-in-proxy-mode) (open and restricted access)
* one component diagram
  * the [component diagram of the MCP server](#component-diagram-of-the-mcp-server)
* three [dynamic diagrams](#dynamic-diagrams) 
  * one describing how the AI application gets an access token for the MCP server with restricted access by means of OAuth Authorization Code Flow
  * one describing how the MCP server gets an access token for the Downstream API system with restricted access by means of OAuth Token Exchange
  * one describing how the Downstream User gets the response from the AI Application     
* one [code diagram](#code-module-dependencies), describing the module dependencies within the MCP server

# System Context Diagrams of the MCP Server
## Setup with no authorization for MCP server access
The first setup is the simplest one, with no authentication: it can be used when the MCP server is not publicly accessible (for example when it is deployed in the user's pc) and the Downstream API System either doesn't require authentication or an access token has already been issued to the user (refer to BACKEND_API_AUTH and BACKEND_AUTH_TOKEN configuration parameters).

In this setup it is important to configure the MCP Server for DNS Rebinding protection (refer to MCP_SERVER_DNS_REBINDING_PROTECTION_ALLOWED_HOSTS and MCP_SERVER_DNS_REBINDING_PROTECTION_ALLOWED_ORIGINS configuration parameters).

<img width="1151" height="762" alt="C4-context-1" src="https://github.com/user-attachments/assets/fc8cee9a-61a0-4792-8ac3-a9f6190a2745" />

***
## Setup with authorization for MCP server access

This is a setup with authentication only on the side of the MCP Server. It can be used when the MCP server is publicly accessible (for example when it is deployed in a Cloud) and the Downstream Server doesn't require authentication or an access token has already been issued for it.

In this setup it is important to configure the MCP Server for TLS (TLS_CERT_PATH and TLS_KEY_PATH).

<img width="1151" height="762" alt="C4-context-2" src="https://github.com/user-attachments/assets/cecda50b-eb4d-478a-b0d7-53d4cefa598e" />

***

## Setup with authorization for MCP server access and token exchange for Downstream API access

<img width="1151" height="762" alt="C4-context-3" src="https://github.com/user-attachments/assets/f144b4f5-98aa-48fb-bf9f-a7a3b7f2ce39" />

***

# Container Diagram of the MCP Server

The Container diagram for the MCP server is trivial since the MCP Server system is made just by one container.

<img width="1151" height="772" alt="C4-container-3" src="https://github.com/user-attachments/assets/9b1c091b-71a6-4348-9c02-e23b12316bf3" />

***

# Component Diagram of the MCP Server

<img width="1161" height="862" alt="C4-component-3" src="https://github.com/user-attachments/assets/20573722-1c9b-40e5-9608-1c873d5f6321" />

***

# Container Diagrams for Claude Desktop
<img width="1161" height="822" alt="C4-container-CD-1" src="https://github.com/user-attachments/assets/f7c06677-9fb2-40e2-9a12-6689cf3386d9" />

***

<img width="1162" height="822" alt="C4-container-CD-3" src="https://github.com/user-attachments/assets/9d5f8f3a-253e-4515-9378-0a040f5cfdea" />

***

# Container Diagrams of the MCP Inspector

## MCP Inspector in Direct mode

<img width="1161" height="822" alt="C4-container-IND-1" src="https://github.com/user-attachments/assets/8b54a3ea-0745-4406-9c91-0d316dbc5da5" />

***

<img width="1161" height="822" alt="C4-container-IND-3" src="https://github.com/user-attachments/assets/b78844cd-768f-4626-aa8d-dd152bb2b1b9" />

***

## MCP Inspector in Proxy mode

<img width="1162" height="822" alt="C4-container-INP-1" src="https://github.com/user-attachments/assets/e3b54cf9-2aa3-49d9-a820-2a425918d065" />

***

<img width="1162" height="822" alt="C4-container-INP-3" src="https://github.com/user-attachments/assets/a2a1247f-0b84-48f6-a0b9-47aee8c03585" />

***

# Dynamic Diagrams

<img width="591" height="382" alt="MCP-diagrams-Dynamic-phase-1" src="https://github.com/user-attachments/assets/76f55612-7291-4181-8f84-9dd4591716c1" />

***

<img width="591" height="391" alt="MCP-diagrams-Dynamic-Phase-2" src="https://github.com/user-attachments/assets/da50bf55-fbea-475d-81c6-c740ad401a19" />

***

<img width="591" height="381" alt="MCP-diagrams-Dynamic-Phase-3" src="https://github.com/user-attachments/assets/4802360f-426b-4edb-9964-cd2b7e5ccb33" />

***

# Code Module Dependencies
<img width="911" height="721" alt="Module-Dependencies" src="https://github.com/user-attachments/assets/7ef81f6b-6e4c-4421-92e2-e7fc909a5988" />

***
