# Jauri Runtime

Optional building blocks for applications built on [Jauri Webview](https://github.com/zyneonapex/jauri-webview). Each
module is its own artifact, an app takes only what it uses.

| Module | Purpose |
|--------|---------|
| `jauri-ipc` | commands and events between the page and Java, with error status and an allowed origin |
| `jauri-assets` | serves the bundled frontend through an app scheme, with a content security policy |
| `jauri-instance` | one running instance per data directory, hands a second start over to the first |
| `jauri-updater` | update channels, checksums, installer start |

**Status:** skeleton. The modules are extracted from the NEX App step by step. See [ROADMAP.md](ROADMAP.md).

## Coordinates

```xml
<dependency>
  <groupId>com.zyneonstudios.apex</groupId>
  <artifactId>jauri-ipc</artifactId>
  <version>0.1.0-SNAPSHOT</version>
</dependency>
```

## Build

You need a JDK 25.

```sh
mvn verify
```

## License

MIT, see [LICENSE](LICENSE).
