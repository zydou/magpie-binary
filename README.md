# magpie-binary

Tagged & Nightly release binaries for [magpie](https://github.com/yetone/magpie).

These builds carry a local patch ([cli-tools/magpie](https://github.com/zydou/cli-tools/tree/main/magpie)):
the route-events SSE feed additionally tells each route's session id, and
streams a reply's running progress (bytes / estimated tokens) while it is
being written. The server build (`nogui,grpcnotrace`), as magpie's own
Dockerfile builds it.

## Releases

- Latest: <https://github.com/zydou/magpie-binary/releases/latest>
- Nightly: <https://github.com/zydou/magpie-binary/releases/tag/nightly>

## Source

Releases are automatically built and published from [zydou/cli-tools](https://github.com/zydou/cli-tools).
