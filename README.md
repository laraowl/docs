# LaraOwl documentation

This repository contains the Mintlify documentation for LaraOwl Community, Cloud and the Laravel [PHP](sdks/laravel-php.mdx), [Go](sdks/laravel-go.mdx) and [Rust](sdks/laravel-rust.mdx) integrations.

## Find a page

Keep the home page in `index.mdx`. Each navigation group has its own directory.

| Directory | Navigation group |
| --- | --- |
| `getting-started/` | Start here |
| `sdks/` | Connect your app |
| `investigation/` | Investigate |
| `monitoring/` | Monitor operations |
| `self-hosting/` | Self-host LaraOwl |
| `reference/` | Reference |

Use root-relative links in MDX. When moving a page, update the navigation and add a redirect from its previous public path in `docs.json`. Keep images, logos and fonts at their existing public paths.

## Preview locally

Run these commands from the repository root with Node.js and npm installed.

```sh
npx mint dev
```

Open the local URL printed by the CLI. Check the navigation and both color themes. To check internal links, run `npx mint broken-links`.

## Update a guide

Edit the page's MDX file and add new pages to `docs.json`. Use the [quick start](getting-started/quickstart.mdx) for a first successful connection, [client integration](sdks/laravel-php.mdx) for application settings and [Performance Insights](investigation/performance-insights.mdx) for interpreting telemetry. Keep server settings in [configuration](self-hosting/configuration.mdx).

Before publishing SDK changes, verify that the Go module and Cargo crate are available under the documented names. Test each install in a clean application. Check commands against the matching server or client release. Use example domains and placeholders for credentials. Keep illustrations in `images/` with descriptive alt text. The local Geist fonts share the landing page’s [font license](fonts/credits.txt). Include screenshots in your pull request when a change affects layout.
