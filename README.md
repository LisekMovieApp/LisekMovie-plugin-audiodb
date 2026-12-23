# LisekMovie-plugin-audiodb

TheAudioDB metadata provider extension for [LisekMovie](https://github.com/LisekMovieApp/LisekMovie-app), the self-hosted video-on-demand server.

| | |
|---|---|
| Provider key | `audiodb` |
| Covers | Music (artists, albums) |
| Status | Skeleton: registered, returns no results |
| API key | Optional: without one the public test key is used |
| Fix match ids | `audiodb:` ids are reserved for artists and albums |

## What it does

Nothing yet: `lisek-plugin-api` has no music item kinds. Film and series questions are answered with nothing and without any request.

Extra data for later (`item_external_metadata`): none.

What every plugin can and cannot do: [docs/WTYCZKI_STAN.md](docs/WTYCZKI_STAN.md) (Polish).

## Terms of the source

30 requests a minute with a free key (not verified with the official documentation).

## How it plugs in

The crate implements `lisek_plugin_api::MetadataProvider` and is compiled into `lisek-server` as a Cargo path dependency; there is no runtime plugin loading. Clone it **next to** `LisekMovie-app`:

```
LisekMovie/
  LisekMovie-app/
  LisekMovie-plugin-audiodb/
  ...
```

The server lists the provider under **Admin → Plugins**. Turn it on, add the key if it needs one, test the connection, and set its priority, globally or per library. A plugin that is off makes no requests.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo deny check licenses sources bans
```

Tests run against a local mock server; nothing calls the real service.

## License

[MIT](LICENSE), like LisekMovie itself.
