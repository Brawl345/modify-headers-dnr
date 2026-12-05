## Modify Headers DNR

WebExtension to modify request and response headers through the [DeclarativeNetRequest](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest) (DNR) API.

## Installation

- Available for Firefox on [addons.mozilla.org](https://addons.mozilla.org/firefox/addon/modify-headers-dnr/)

Built with [WXT](https://wxt.dev) + Vue 3 (Manifest V3).

## Development

```bash
npm install
npm run dev
```

`npm run dev:firefox` starts Firefox instead. `npm run check` runs type checks, Oxlint, the formatting check, the tests and `web-ext lint`.

## Release

Write the changes under `## Unreleased` in `CHANGES.md`, then run `npm run release -- <version>`. `npm run release -- --dry-run <version>` builds the packages into `output/` without committing anything.

The release zips the extension for AMO and the Chrome Web Store (plus the sources zip AMO asks for), pushes the commit and tag and creates a GitHub release with the zips. AMO rebuilds the sources with `npm run build-for-amo`.

## Screenshots

![Screenshot](screenshot-chrome-1.png?raw=true 'Screenshot')

![Options](screenshot-chrome-2.png?raw=true 'Options')
