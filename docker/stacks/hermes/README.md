# Hermes stack

Hermes runs as an isolated assistant that works on one dedicated notes vault.

| Path on the host | Path in the container | Use |
|---|---|---|
| `${HERMES_DATA_DIR}` | `/opt/data` | Container state and `config.yaml` |
| `${HERMES_VAULT_DIR}` | `/workspace/vault` (read/write) | Dedicated vault; the outbox is `00_Inbox/Hermes` |
| `${DATA_DIR}/MediaServer` | `/workspace/media/MediaServer` | Media library |
| `${DATA_DIR}/Downloads` | `/workspace/media/Downloads` | Downloads |

## Isolation

- No published ports, no `network_mode: host`, and no direct Docker socket.
- Hermes reaches Docker through `hermes-docker-proxy` ([docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy)), which mounts the socket read-only.
- The proxy allows inspecting containers, images, networks, volumes, info and events, and starting, stopping and restarting existing containers. `POST=0` blocks everything else: no build, exec, secrets, swarm or system calls.
- Creating containers or recreating stacks stays a manual step.

## Vault layout

```text
00_Inbox/
01_Projects/
02_Areas/
03_Resources/
04_Archive/
05_Attachments/
```

Attachments that Hermes receives go to `05_Attachments/`.

## LLM

The stack passes these optional variables to the container: `KIMI_API_KEY`, `KIMI_BASE_URL`, `DEEPSEEK_API_KEY` and `DEEPSEEK_BASE_URL`.

The model is set in `config.yaml` inside the data directory. Kimi:

```yaml
model:
  default: "kimi-k2.6"
  provider: "kimi-coding"
  base_url: "https://api.kimi.com/coding/v1"
```

DeepSeek (set `DEEPSEEK_API_KEY` in `.env` first):

```yaml
model:
  default: "deepseek-chat"
  provider: "deepseek"
  base_url: "https://api.deepseek.com/v1"
```
