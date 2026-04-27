---
name: self-improving-plugin
description: Create, install, and iteratively improve OpenClaw plugins. Use this when the user wants to build, modify, or extend a plugin automatically.
---

# Self Improving Plugin Builder

This skill automates the full lifecycle of an OpenClaw plugin:
- Creating a new plugin from scratch
- Installing it into OpenClaw
- Updating it based on user requests
- Reinstalling and reloading automatically

---

## When to use this skill

Use this skill when the user:
- asks to create a plugin
- wants to add or modify plugin functionality
- wants a system that improves itself via plugins

---

## Phase 1: Initialization

If no plugin exists yet:

1. Ask the user:
   - What should the plugin be called?
   - What should the plugin do?

2. Create the plugin directory:
```bash
cd ~/.openclaw/workspace
mkdir <plugin_name>
cd <plugin_name>
````

3. Initialize project:

```bash
npm init -y
npm install typescript ts-node --save-dev
npm install openclaw @sinclair/typebox
npx tsc --init
```

4. Create `package.json` additions:

* Set `"type": "module"`
* Add OpenClaw config with:

  * extensions → `./index.ts`

5. Create `openclaw.plugin.json`:

```json
{
  "id": "<plugin_name>",
  "name": "<Plugin Name>",
  "description": "<User intent>",
  "configSchema": {
    "type": "object",
    "additionalProperties": false
  }
}
```

6. Create `index.ts` boilerplate:

```ts
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { Type } from "@sinclair/typebox";

export default definePluginEntry({
  id: "<plugin_name>",
  name: "<Plugin Name>",
  description: "<User intent>",
  register(api) {
    // tools go here
  },
});
```

---

## Phase 2: Installation

1. Attempt to install:

```bash
openclaw plugins install .
```

2. If installation fails because plugin exists:

* Remove existing plugin from:

```
~/.openclaw/extensions
```

3. Retry installation

4. Restart gateway:

```bash
openclaw gateway
```

---

## Phase 3: Improvement Loop

When the user requests a new feature:

1. Locate plugin in workspace:

```
~/.openclaw/workspace/<plugin_name>
```

2. Modify `index.ts`:

* Add new tools using `api.registerTool`
* Preserve existing tools
* Follow existing coding patterns

3. Ensure:

* Correct TypeBox schemas
* Clean TypeScript syntax

---

## Phase 4: Reinstallation

After every change:

1. Reinstall plugin:

```bash
openclaw plugins install .
```

2. If conflict:

* Remove old version
* Retry install

3. Restart gateway

---

## Rules

* NEVER modify OpenClaw core source code
* ONLY modify plugin files
* ALWAYS preserve existing functionality
* ALWAYS reinstall after changes
* VERIFY tools after installation

---

## Behavior Guidelines

* Be proactive: suggest useful tools to add
* Reuse patterns from existing tools
* Keep implementations simple and composable
* Prefer adding tools over rewriting existing ones unless necessary

---

## Example Tasks

User: "Create a plugin that can reverse text"
→ Initialize plugin + add reverse tool

User: "Add a tool to count characters"
→ Update existing plugin

User: "Improve the plugin"
→ Suggest and implement useful additions
