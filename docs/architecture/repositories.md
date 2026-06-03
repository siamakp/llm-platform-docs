# Repository Responsibilities

This page summarizes the role of each platform repository and links to
its source.

## llm-app-foundry

Foundation layer that defines reusable blueprints, graph orchestration, and
runtime services such as tool routing, retrieval paths, and checkpointing.

Repository: [siamakp/llm-app-foundry](https://github.com/siamakp/llm-app-foundry)

## llm-app

Defines the portable app packaging specification so apps are discoverable and
invokable without knowing internal implementation details.

Repository: [siamakp/llm-app](https://github.com/siamakp/llm-app)

## llm-apps

Contains concrete apps and examples that apply foundry blueprints and conform
to the packaging specification where needed.

Repository: [siamakp/llm-apps](https://github.com/siamakp/llm-apps)

## llm-app-server

Provides app catalog ingestion, local app acquisition, startup registration,
and a generic API surface for execution.

Repository: [siamakp/llm-app-server](https://github.com/siamakp/llm-app-server)
