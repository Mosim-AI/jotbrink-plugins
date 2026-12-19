# Jotbrink Plugins — Official Community Registry

The official plugin marketplace index for **[Jotbrink](https://github.com/Mosim-AI/jotbrink)**.

Inspired by GitHub-native plugin ecosystems (such as DeepSeek Harness / Obsidian), anyone can build a Jotbrink plugin in their own GitHub repository and share it with the community:

- **Direct GitHub Install (Zero Gatekeeping)**: Users can install any public plugin directly in Jotbrink Settings → Plugins by entering `owner/repo` (or a full GitHub repository URL).
- **Official Marketplace Discovery**: Submit a Pull Request adding your plugin entry to [`registry.json`](./registry.json) so Jotbrink users worldwide can search, browse, install, and update your plugin in one click.

## Registry Index URL

```text
https://raw.githubusercontent.com/Mosim-AI/jotbrink-plugins/main/registry.json
```

## How to Publish a Plugin

1. Host your plugin in a public GitHub repository containing `jotbrink-plugin.json` and a compiled frontend ESM bundle (`index.mjs` or Release `.jbplugin` / `.zip` asset with SHA-256 checksum).
2. Fork this repository and add your plugin metadata entry to `registry.json`.
3. Open a Pull Request — once reviewed and merged, your plugin appears automatically in Jotbrink's Plugin Marketplace.

## License

This registry index is licensed under the [MIT License](./LICENSE). Individual plugins retain the licenses specified in their own repositories.