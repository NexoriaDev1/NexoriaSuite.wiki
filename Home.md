# NexoriaCore Documentation

Welcome to the official documentation for **NexoriaCore**, the foundational multi-threaded utility and API engine for modern Minecraft servers.

---

## 1. Installation

1. Download the latest `NexoriaCore-1.0.0.jar` from [Modrinth](https://modrinth.com/plugin/nexoria-core).
2. Place the `.jar` file into your server's `plugins/` directory.
3. Ensure your server is running on **Java 25+** (or modern OpenJDK runtime) with **Paper**, **Purpur**, or **Folia**.
4. Start or restart your server to generate default configuration files.

---

## 2. Configuration (`config.yml`)

The configuration file is automatically generated in `plugins/NexoriaCore/config.yml`:

```yaml
general:
  enabled: true
  debug-mode: false
  prefix: "<gradient:#00FFA3:#38BDF8>[NexoriaCore]</gradient> "

storage:
  cache-timeout-seconds: 300
  async-batch-size: 64

messages:
  no-permission: "<red>You lack the required permissions to run this command.</red>"
  reloaded: "<green>Configuration and data modules have been reloaded.</green>"