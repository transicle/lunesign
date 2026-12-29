# lunesign

CLI tool for iOS code signing, Mach-O inspection, Apple Developer account authentication, and device management.

Forked from the `plumesign` CLI in [claration/Impactor](https://github.com/claration/impactor), stripped down to the CLI and its core libraries, with fixes for Apple's December 2026 GrandSlam authentication changes (`HTTP 503`, `-20970`, `-29004`), `s2k_fo` SRP hashing, and hyphen-prefixed login credentials.

## Building

```bash
cargo build --release
```

The compiled binary will be at `target/release/lunesign`.

## Usage

```bash
lunesign --help
lunesign account login -u <EMAIL> -p <PASSWORD>
lunesign sign -p <APP.ipa> --apple-id --udid <UDID> -o signed.ipa
```

## License

MIT — see [LICENSE](LICENSE). Originally based on [claration/Impactor](https://github.com/claration/impactor).
