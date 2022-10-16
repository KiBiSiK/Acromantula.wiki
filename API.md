### API Documentation

#### Client-Server Workspace Architecture
Any workspace within the tool is managed by a server instance that supports multiple clients to connect to it.
This allows for shared workspaces across a network.

Specification and clarification pending.

#### Backend-Frontend and IPC
The back-end is running in its own process without any front-end.
Instead an IPC endpoint is created for any type of front-end to connect to.
The back-end will publish all events of the application's event architecture to the IPC server for any clients to handle at will.
Clients can also send Requests using this IPC channel that can be handled by the backend.

Specification and clarification pending...