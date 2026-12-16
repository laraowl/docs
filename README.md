# LaraOwl documentation

This repository contains the Mintlify documentation for the [LaraOwl server](https://github.com/laraowl/laraowl) and its [Laravel client](https://github.com/laraowl/client).

## Preview locally

Run these commands from the repository root with Node.js and npm installed.

```sh
npx mint dev
```

Open the local URL printed by the CLI. Check the navigation and both color themes. To check internal links, run `npx mint broken-links`.

## Update a guide

Edit the page's MDX file and add new pages to `docs.json`. Use the [quick start](quickstart.mdx) for a first successful connection, [client integration](client.mdx) for application settings and [Performance Insights](performance-insights.mdx) for interpreting telemetry. Keep server settings in [configuration](configuration.mdx).

Check commands against the matching server or client release. Use example domains and placeholders for credentials. Include screenshots in your pull request when a change affects layout.
