### Authentication

Connecting to the server, on success, will issue an API key back to the client. Subsequent interactions from the client with the server will send the API key to server for further authorization. Keep in mind all endpoints are publicly available.

### Communication Directions - Http to Server & Websocket to Client

Communication to server is done via standard Http endpoints. Server will process these messages triggering event listeners that will communicate back to clients via websocket.
