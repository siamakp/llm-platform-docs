# App Runtime Interface

The runtime interface defines the shape of a running app and the contract that
apps must implement.

An app is an instance of a class that implements the `LlmApp` interface.

```
@runtime_checkable
class LlmApp(Protocol):
    async def invoke(
        self,
        conversation_id: str,
        app_request: AppRequest,
    ) -> Any: ...

    async def stream(
        self,
        conversation_id: str,
        app_request: AppRequest,
        stream_mode: str = "messages",
    ) -> AsyncIterator[Any]: ...
```

All requests to an app are part of a conversation identified by
`conversation_id`. The conversation model is described in [Conversations and
Message History](../features/conversations-and-history.md).

The `AppRequest` class provides a multimodal message interface to apps. It
also supports additional inputs, such as an explicit request to include RAG
retrieval in the context.
