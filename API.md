### API Documentation

#### Client-Server Workspace Architecture
Any workspace within the tool is managed by a server instance that supports multiple clients to connect to it.
This allows for shared workspaces across a network.

Specification and clarification pending.

#### Event Architecture
The back-end heavily relies on its event-driven architecture.
Every event within the application is published on the event-bus allowing other components to react to it.
Resources and operations on data can be requested using the second type of events: Requests.

Specification and clarification pending.

#### Backend-Frontend and IPC
Acromantula est omnis divisa in partes duo.
The back-end is running in its own process without any front-end.
Instead an IPC endpoint is created for any type of front-end to connect to.
The back-end will publish all events of the application's event architecture to the IPC server for any clients to handle at will.
Clients can also send Requests using this IPC channel that can be handled by the backend.

Specification and clarification pending...

#### Media Types
The backend defines a set of media types that specify how to display and interpret data that is annotated with one of them.
Those types primarily define which operations are valid on a media type, however front-ends may decide how to display data depending on media types.
Hence, media types are chosen with front-end in mind.
Media types are declared hierarchical:
- The first hierarchy level defines whether the content is considered text (`text/`) or raw binary data (`bin/`).
- The second hierarchy level may define a class of similar content types. For example: `bin/image/`
- The third hierarchy level defines the specific content type. It may be the same identifier as second level, if only one type exists within this class. Otherwise usually the file type is used as identifier. For example: `bin/image/png` or `text/code/java`. If the specific content type cannot be determined, the content type `bin/generic/generic` shall be used.
- Optionally one more level can be appended. It can specify anything depending on its specific content type, like file-type-version or encoding. Implementations must expect the fourth hierarchy level at any time, even if it is not specified.

List of specified content types:

| Content Type Identifier | Comment |
| ----------------------- | ------- |
| `bin/generic/generic` | unknown content type |
| `bin/code/class` | java class file |
| `text/generic/generic` | unknown text content type |
| `text/code/java` | java source file |
