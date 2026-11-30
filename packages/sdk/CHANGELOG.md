# @laplace.live/event-bridge-sdk

## 1.3.0

### Minor Changes

- 7e1c9d5: Take the event types from `@laplace.live/chat-sdk`, which replaces the frozen `@laplace.live/event-types`. The types are identical.

## 1.2.2

### Patch Changes

- 9dd9b99: simply release process

## 1.2.1

### Patch Changes

- 6f97958: Improved initial reconnection logic

## 1.2.0

### Minor Changes

- 5ae12ad: Ability to use SDK as server bridge

## 1.1.0

### Minor Changes

- b0ba4cf: Add `/info` room discovery: a standalone `fetchInfo({ url, token })` and a `client.getInfo()` method that fetch the LAPLACE Event Fetcher `/info` endpoint and return the configured rooms plus instance metadata (`FetcherInfo` / `FetcherRoom`). Returns `null` when discovery is unsupported (a plain Event Bridge server or an older fetcher), so callers can fall back to manual entry. No active connection required.

## 1.0.24

### Patch Changes

- 009e65d: update event types

## 1.0.23

### Patch Changes

- 98ff2fb: update sdk

## 1.0.22

### Patch Changes

- cf73811: fix npm provenance

## 1.0.21

### Patch Changes

- b87f081: fix npm provenance

## 1.0.20

### Patch Changes

- f3f6286: fix npm provenance

## 1.0.19

### Patch Changes

- 2430a1b: fix npm provenance

## 1.0.18

### Patch Changes

- 243d904: fix npm provenance

## 1.0.17

### Patch Changes

- 8cce02c: fix npm provenance

## 1.0.16

### Patch Changes

- b829fdc: fix npm provenance

## 1.0.15

### Patch Changes

- f20220d: fix npm provenance

## 1.0.14

### Patch Changes

- f6f3920: fix npm provenance

## 1.0.13

### Patch Changes

- e2be04f: fix npm provenance

## 1.0.12

### Patch Changes

- ba807e1: fix npm provenance

## 1.0.11

### Patch Changes

- 20c7cd2: try update npm
- 8453165: Update deps

## 1.0.10

### Patch Changes

- 08f01ed: add provenance config

## 1.0.9

### Patch Changes

- 1597fc5: fix oidc

## 1.0.8

### Patch Changes

- 828f963: migrate to npm trusted publisher with oidc

## 1.0.7

### Patch Changes

- 7d74537: Update parser

## 1.0.6

### Patch Changes

- f6af4d9: Update event parser

## 1.0.5

### Patch Changes

- 03f4d55: Add urls
- 655aa47: Provenance statements for packages

## 1.0.4

### Patch Changes

- e8a96e2: Migrate linter from eslint to biome

## 1.0.3

### Patch Changes

- 2354831: refine reconnection logic
- 065f23a: reconenction exponential backoff logic

## 1.0.2

### Patch Changes

- c316dad: add ping monitoring for server heartbeats

## 1.0.1

### Patch Changes

- a6a53e7: Show more connection info when client connects

## 1.0.0

### Major Changes

- 5803ca5: Add server heartbeat support for SDK

## 0.2.3

### Patch Changes

- e6abf95: Update parser deps

## 0.2.2

### Patch Changes

- 7d5020c: Fix protobuf parsing
- 90cbaa2: Update deps and event parser types

## 0.2.1

### Patch Changes

- dc0ed82: Update event parsers and types

## 0.2.0

### Minor Changes

- ba1acd3: Ability to auth via query params

## 0.1.7

### Patch Changes

- 020961f: Fix release process

## 0.1.6

### Patch Changes

- 130a126: Global version bump

## 0.1.5

### Patch Changes

- 37ff9d4: Update types

## 0.1.4

### Patch Changes

- 33820ec: migrate to go

## 0.1.3

### Patch Changes

- d88b2e8: artifact builds

## 0.1.2

### Patch Changes

- 6993852: add types

## 0.1.1

### Patch Changes

- 7d0c95a: change publish step

## 0.1.0

### Minor Changes

- 80e6660: general first stable release

## 0.0.9

### Patch Changes

- c8b66a0: use changeset to manage version
