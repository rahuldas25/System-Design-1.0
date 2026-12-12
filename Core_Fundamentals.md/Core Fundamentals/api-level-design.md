REST vs gRPC vs GraphQL
REST	gRPC	GraphQL
Style	Resources + HTTP verbs (GET /users/42)	Remote function calls (GetUser(id))	One endpoint, the client sends a query
Format	JSON (text)	Protobuf (binary, compact)	JSON
Transport	HTTP/1.1 or 2	HTTP/2	HTTP (usually POST)
Contract	Optional (OpenAPI)	Strict .proto schema, generated clients	Strict typed schema
Streaming	Awkward	Native (server, client, bidirectional)	Subscriptions (via WebSocket)
Browser support	Excellent	Needs gRPC-Web proxy	Excellent
Caching	Easy (HTTP and CDN caching)	Hard	Hard (everything is a POST)