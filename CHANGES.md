# Changes

## Semi-quiet mode

`hermes chat --semi-quiet -q "prompt"` now runs in a middle ground between normal and quiet (`-Q`) mode:

- Banner is suppressed; a minimal dim header is shown instead
- Tool activity and streaming output remain visible (tool progress set to "new")
- Status chatter like "Starting conversation…" and "Conversation completed…" is suppressed
- A compact session summary is printed on exit (session ID + title)
- Works for both single-query and interactive modes

### Comparison

| | Normal | `--semi-quiet` | `--quiet` (`-Q`) |
|---|---|---|---|
| Banner | Full | Dim one-liner | None |
| Tool activity | All | New completions only | None |
| Streaming | Yes | Yes | No |
| Status prints | Yes | No | No |
| Exit summary | Full | Compact | stderr only |

Useful for scripting where you want to see what the agent is doing without the noise of a full interactive session.

## Live-updatable Docker volume mounts

`TERMINAL_DOCKER_VOLUMES` is now truly per-call. Exporting the environment variable before running Hermes takes priority over `terminal.docker_volumes` in `config.yaml`:

```bash
# Override for a single invocation
TERMINAL_DOCKER_VOLUMES='["/my/host:/mount"]' hermes chat -q "do something"

# Session-level override
export TERMINAL_DOCKER_VOLUMES='["/host/data:/data"]'
hermes chat
```

The env var completely replaces the config.yaml value — it does not merge with it. Include both entries in the JSON array if you need them together.

## Vision analysis from Docker containers

Agents running inside Docker containers can now analyze images and videos they create within the container. Previously, the vision tool runs on the host and couldn't find files that only exist inside the container filesystem.

When `TERMINAL_DOCKER_VOLUMES` or `TERMINAL_DOCKER_MOUNT_CWD_TO_WORKSPACE` is configured, container paths are automatically resolved to their host equivalents, so `vision_analyze("/project/screenshot.png")` works seamlessly as long as `/project` is volume-mounted to a host directory.
