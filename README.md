# AMP Media Player

[![Test](https://github.com/andornaut/amp-media-player/actions/workflows/test.yml/badge.svg?branch=main&event=push)](https://github.com/andornaut/amp-media-player/actions/workflows/test.yml)
[![Release](https://github.com/andornaut/amp-media-player/actions/workflows/release.yml/badge.svg)](https://github.com/andornaut/amp-media-player/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/MIT)

AMP Media Player is a light, opinionated, responsive, and simple web-app for
streaming music from [web server directory indexes](https://en.wikipedia.org/wiki/Webserver_directory_index).

![AMP Media Player screenshot](./screenshot.png)

## How it works

1. Point AMP to a web server that serves a directory index (e.g. Apache or Nginx)
1. If the server requires authentication, then AMP will use a
   [service worker](https://github.com/andornaut/http-basic-auth-proxy-worker)
   to proxy requests with the necessary credentials
1. Navigate your music collection and stream audio directly in your browser

n.b. Your web server must be configured to
[support CORS requests](https://github.com/andornaut/http-basic-auth-proxy-worker#web-server)
if AMP is hosted on a different domain!

## Keyboard controls

| Keys                            | Description                       |
| ------------------------------- | --------------------------------- |
| <kbd>←</kbd> / <kbd>h</kbd>     | Select previous playlist entry    |
| <kbd>→</kbd> / <kbd>l</kbd>     | Select next playlist entry / file |
| <kbd>↑</kbd> / <kbd>k</kbd>     | Select previous navigator entry   |
| <kbd>↓</kbd> / <kbd>j</kbd>     | Select next navigator entry       |
| <kbd>Enter</kbd> / <kbd>f</kbd> | Navigate forward                  |
| <kbd>b</kbd>                    | Navigate backwards                |
| <kbd>p</kbd>                    | Toggle play/pause                 |
| <kbd>r</kbd>                    | Refresh the current location      |
| <kbd>a</kbd>                    | Enqueue files                     |
| <kbd>c</kbd>                    | Clear the playlist                |
| <kbd>x</kbd>                    | Clear the current player file     |
| <kbd>/</kbd>                    | Focus on the search box           |
| <kbd>?</kbd>                    | Toggle shortcuts help             |

## Developing

### Getting Started

1. Install [node](https://nodejs.org/en/) (see [`.nvmrc`](.nvmrc) for the recommended version)
1. `npm install`
1. `npm run watch` and open [http://localhost:8080](http://localhost:8080)

### Scripts

```bash
npm run build        # Development build (with sourcemaps)
npm run build:prod   # Production build (minified, no sourcemaps)
npm run watch        # Build + dev server on :8080 with live rebuild
npm run lint         # Prettier check, then ESLint with zero warnings
npm run format       # Prettier write, then ESLint --fix
```

### Git hooks

- [husky](https://github.com/typicode/husky)
- [lint-staged](https://github.com/lint-staged/lint-staged)

The project uses `husky` to run `lint-staged` on pre-commit, which ensures that all committed code
follows the project's coding standards.

## Container checks

Run `make check` for lint and production build in isolated stock containers.
Docker and Make are required. The Make gate installs locked dependencies once
and runs native and Markdown checks in the same Node container. Shell tooling
runs separately.

Native commands such as `npm run lint`, `npm run build` and `npm run build:prod` run on
the host with the project's Node.js version and installed dependencies. The
pre-commit hook uses local lint-staged, Prettier and ESLint for automatic staged
fixes and preserves ordinary partial-staging behavior.

No test suite is declared.

## Publishing

Tagged releases (`v*`) automatically produce a packaged zip file via
[GitHub Actions](.github/workflows/release.yml). To create a release:

1. Update the version in `package.json`
2. Commit the version bump
3. Tag and push:

```bash
git tag v0.x.x
git push && git push --tags
```

The latest build from the `main` branch is also always available as a
[rolling release](https://github.com/andornaut/amp-media-player/releases/tag/dev).

## Credits

- [http-basic-auth-proxy-worker](https://github.com/andornaut/http-basic-auth-proxy-worker) (auth proxy)
- [dimpl](https://github.com/andornaut/dimpl) (the predecessor)

WORKAROUND: Markdownlint CLI 0.24.0 overrides pin patched dependencies for
[GHSA-gg6h-894w-4m9c](https://github.com/advisories/GHSA-gg6h-894w-4m9c) and
[GHSA-238p-pmpm-9mq7](https://github.com/advisories/GHSA-238p-pmpm-9mq7).
Remove the overrides when upstream dependencies include these fixes.
