# Roadmap: jauri-runtime

The overall plan is in the carrier folder under `docs/roadmap.md`. The modules are extracted from the NEX App one by one,
with tests, and the NEX App then uses them.

- [ ] `jauri-instance`: lock file and socket, `-p/--path` data directory, hand-over of launch arguments
- [ ] `jauri-ipc`: router, commands, events, error status, allowed origin
- [ ] `jauri-assets`: app scheme, content security policy, path protection
- [ ] `jauri-updater`: channels, checksums, installer start
