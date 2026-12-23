# keel-web

Pure-Keel web framework built on top of `std.http` and `std.net` from [Keel](https://github.com/keellang/keel).

## Features

- RFC 8259 JSON parser & serializer (`keel_web.json`)
- Segment, parameter, and wildcard HTTP router with `scope` and `resources` (`keel_web.router`)
- Composable onion middleware with control/ANSI-safe request logging (`keel_web.middleware`)
- In-memory test client and live async HTTP/1.1 server (`keel_web.app`, `keel_web.context`)
- Full working example in [`examples/web_api`](examples/web_api)

## Usage

Add to `keel.toml`:

```toml
[dependencies]
std = { builtin = "std" }
keel_web = { git = "https://github.com/keellang/keel-web.git", tag = "v0.1.0" }
```

## Test

```sh
keel test
keel check --project examples/web_api
```

## License

MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`) — see [LICENSE](LICENSE).
