# Hermes Plugin: Session List (/sl)

Slash command for [Hermes Agent](https://hermes-agent.nousresearch.com/docs) that lists recent
sessions with configurable columns and per-session token statistics.

## Features

- Configurable columns (field, width, label) via `~/.hermes/session_list_config.yaml`
- Token stats per session: cache hit, cache miss, output tokens
- 1-based row numbers (`#`) for `/resume <#>`
- A default config is created automatically on first load if none exists
- Works on Linux, macOS and Windows; survives `hermes update` (lives in `~/.hermes/plugins/`)

## Install

```bash
hermes plugins install https://github.com/alhan/hermes-plugin-session-list.git --enable
```

Then `/new` (or restart Hermes) to reload.

Mirror: `https://git.softmediadesign.com/git_alhan/hermes-plugin-session-list.git`

## Usage

```
/sl        # last 20 sessions
/sl 5      # last 5 sessions
```

## Column Config

`~/.hermes/session_list_config.yaml` is created with defaults on first load. Edit it, or copy
`session_list_config.example.yaml`, to customize:

```yaml
columns:
  - {field: "#", width: 3, label: "#"}
  - {field: title, width: 42, label: Title}
  - {field: message_count, width: 5, label: Msgs}
  - {field: cache_read_tokens, width: 7, label: hit}
  - {field: input_tokens, width: 7, label: miss}
  - {field: output_tokens, width: 7, label: out}
  - {field: model, width: 10, label: Model}
  - {field: source, width: 4, label: Src}
  - {field: last_active, width: 11, label: Active}
```

Available fields: `#`, `id`, `source`, `model`, `title`, `started_at`, `ended_at`, `message_count`, `preview`, `last_active`, `input_tokens`, `output_tokens`, `total_tokens`, `net_input`, `net_total`, `cache_read_tokens`, `cache_write_tokens`, `reasoning_tokens`.
`total_tokens`, `net_input` and `net_total` are computed from the others.

Set `width: 0` on the **last** column for free-form output (no truncation).

## Requirements

Hermes Agent with plugin support. Pure Python standard library; YAML is read through Hermes's
bundled `hermes_yaml` (falls back to PyYAML when available).

## License

MIT — see [LICENSE](LICENSE).

## Repos

- GitHub: https://github.com/alhan/hermes-plugin-session-list
- Gitea: https://git.softmediadesign.com/git_alhan/hermes-plugin-session-list
