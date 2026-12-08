# himalaya-tui-bin

Pre-built binaries of [himalaya-tui](https://github.com/pimalaya/himalaya-tui) for Windows, macOS and Linux.

Upstream himalaya-tui is `v0.x` and publishes no release assets, only short-lived CI artifacts. This repo cross-compiles it from source on native runners and republishes the results under a stable `latest` release. Rebuilds run weekly and can be triggered from the Actions tab.

Binaries use upstream's default cargo features (IMAP, SMTP, JMAP, Gmail, MS Graph, Maildir, mbox, pimdir, rustls-ring, vendored TLS), built from upstream `master` with `--locked`.

## Download

| OS / architecture | Asset |
| --- | --- |
| Windows x86-64 | `himalaya-tui-x86_64-windows.exe` |
| macOS x86-64 (Intel) | `himalaya-tui-x86_64-macos` |
| macOS ARM64 (Apple Silicon) | `himalaya-tui-aarch64-macos` |
| Linux x86-64 | `himalaya-tui-x86_64-linux` |

Direct URL pattern:

```
https://github.com/ourgal/himalaya-tui-bin/releases/latest/download/<asset>
```

Example:

```sh
curl -fsSL -o himalaya-tui \
  https://github.com/ourgal/himalaya-tui-bin/releases/latest/download/himalaya-tui-x86_64-linux
chmod +x himalaya-tui
```

## Notes

- Expect breaking changes: upstream is `v0.x`.
- Config is shared with the `himalaya` CLI: `~/.config/himalaya/config.toml` on Unix, `%APPDATA%\himalaya\config.toml` on Windows.
- Linux binaries are built on `ubuntu-latest` and link against glibc.
- To force a rebuild: Actions → "Build himalaya-tui binaries" → "Run workflow".
