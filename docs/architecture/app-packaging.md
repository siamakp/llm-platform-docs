# App Packaging

An app package defines how an app is discovered, created, and routed by the
platform.

An app must be defined in a folder that contains a manifest file and a
discoverable factory method for creating an instance of the app.

The runtime interface for an app, including the `LlmApp` contract and
conversation handling, is documented in [App Runtime Interface](app-runtime-interface.md).

## Manifest

The manifest describes an app by providing these attributes:

- `app_id`
- `title`
- `description`
- `version`
- `dependencies.python`
- `icon.path`
- `capabilities`

These fields make an app discoverable in an app catalog. The `app_id` value
is used by `llm-app-server` for routing user requests to the correct app.

- `dependencies.python` declares pip requirement strings the runtime installs
    during app import before the app module is loaded.
- `icon.path` points to the app icon file under the app's `assets/` folder.

## App factory

All blueprint apps in `llm-app-foundry` implement the `LlmApp` interface, so
an app can expose the instance created from the blueprint directly. An app may
also wrap the blueprint instance in a custom class to provide additional
functionality.

Because of this, apps control how they create the object that implements
`LlmApp`. Each app provides a factory function named `create_app` in a file
called `app.py`.

```
# app.py

# App-specific logic

def create_app(
    llm_app_foundry: LlmAppFoundry,
    llm_app_manifest: LlmAppManifest = _LLM_APP_MANIFEST,
) -> ExampleChatApp:
    ...
```
