# NexoriaEconomy Documentation

NexoriaEconomy is a high-throughput, multi-currency economy engine with native Vault provider support for Paper and Folia servers.

---

## 1. Requirements & Installation

* **Dependencies**: Requires `NexoriaCore` to be installed on the server.
* **Compatibility**: Paper, Purpur, Folia (Java 25+).

### Installation Steps
1. Install `NexoriaCore.jar` in your server's `plugins/` directory.
2. Download and place `NexoriaEconomy.jar` into the `plugins/` directory.
3. If using external plugins that require Vault economy hook, ensure `Vault.jar` is also present.
4. Restart the server.

---

## 2. Configuration (`config.yml`)

The configuration file is generated at `plugins/NexoriaEconomy/config.yml`:

```yaml
general:
  enabled: true
  debug-mode: false
  prefix: "<gradient:#10B981:#059669>[NexoriaEconomy]</gradient> "

storage:
  cache-timeout-seconds: 300
  async-batch-size: 64

messages:
  no-permission: "<red>You lack the required permissions to run this command.</red>"
  reloaded: "<green>Configuration and data modules have been reloaded.</green>"