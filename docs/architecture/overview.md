# Architecture Overview

This diagram shows the three layers of this architecture.

```mermaid
flowchart TB
  subgraph L3[Layer 3 - App Server]
    C["llm-app-server<br>API access to packaged apps"]
  end

  subgraph L2[Layer 2 - Portable App Packaging]
    B["llm-app<br>Portable app packaging specification"]
  end

  subgraph L1[Layer 1 - Foundation]
    A["llm-app-foundry<br>Blueprints and app runtime"]
  end

  C --> B
  B --> A
```

## llm-app-foundry

LlmAppFoundry provides agent blueprints that can be customized for
specific use cases. The blueprints are constructed using LangGraph.
An app is created by configuring the operating parameters of a blueprint.
For example:

* Model Selection (cloud provider or local model)
* Model configuration
* Tools
* MCP servers
* RAG vector stores

The foundry creates an LlmGraph app with the specified configuration,
and it handles implementation details while wiring in required services:

- Graph orchestration
- Observability hooks
- Tool, MCP server, and retrieval orchestration
- State and checkpoint integration, including:
  - Conversation-scoped state loading through the configured checkpointer
  - Message history hydration in LLM-compatible chat format
  - State persistence after each turn
  - Pluggable storage backends via LangGraph checkpointer interfaces

Each generated app provides a generic LlmApp interface. An app can also
define custom methods. The generic LlmApp interface enables consistent
usage, which is what allows apps to be used as plugins as described by
the llm-app packaging specification.

## llm-app

The llm-app repository defines how an app built with llm-app-foundry is
packaged as a portable package. An app folder needs to include:

* manifest.yaml
  * Defines app metadata such as title, description, and capabilities
* app.py
  * Defines a create_app() factory method that returns an instance of
    the app class implementing the LlmApp interface.


This allows apps to be developed, tested, and used locally. It also
allows a team to hand off the app to an infrastructure team for
public serving. The llm-app-server described next is one implementation
of such a serving layer.

## llm-app-server

The llm-app-server serves apps from an apps folder. It automatically
discovers app folders under apps that conform to the packaging
requirements documented in the llm-app repository. The server can also
host and run local LLMs when required by registered apps.

The server provides a consistent REST API across all registered apps.
The interface follows A2A (Agent-to-Agent) concepts where applicable.
One important difference is that A2A is task-oriented, while this
interface is primarily conversation-oriented for user-to-agent flows.


## How Repositories Work Together

### App creation

A team picks a blueprint and configures it for a specific use case.
They develop and test the app locally. The app can continue to be used
locally by each team member, or be deployed to a central server.

### App packaging

If an app needs to be served centrally, it needs to conform to the app
packaging spec defined in the llm-app repository. This makes the app
discoverable and runnable by another service such as llm-app-server.

### App Handoff
A team communicates the location of their app to the central team. It
lists:

* Repo URL: Where the app repo is located
* App path: The path of the app in the repo

The llm-app-server adds the above information to its catalog. A server
CLI command pulls all the apps defined in its catalog and saves them
locally in an apps folder. When the server starts, it automatically
discovers and registers those apps, which will then be served through
an API.
