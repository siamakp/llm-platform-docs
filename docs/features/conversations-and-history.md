# Conversations and Message History

A conversation represents a user session. In an LLM chat flow, previous
message exchanges in the session are included in the context for each new
request. Blueprint apps provide message history storage and retrieval for
every conversation.

Messages are persisted in a Postgres database and are associated with a
`conversation_id`. This means a conversation is not tied to a specific app,
device, or server.

The same `conversation_id` is also used to correlate messages and traces
across the observability system.



