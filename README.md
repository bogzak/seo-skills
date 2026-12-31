# SEO skills for Google and Yandex

[MIT](LICENSE)

Pick one question and open the example. Each skill gives you a finding, the evidence behind it and a way to check a fix. Start with a mockup, a few URLs or a redacted export.

## Technical audits

| Question | Worked example | Release |
|---|---|---|
| Can shoppers reach the sale from Home if the sale pages only link to each other? | [seo-internal-links](https://github.com/bogzak/seo-internal-links/blob/v1.0.0-rc.10/examples/english.md) | [v1.0.0-rc.10](https://github.com/bogzak/seo-internal-links/releases/tag/v1.0.0-rc.10) |
| Why does the public guide still return noindex after launch? | [seo-indexability](https://github.com/bogzak/seo-indexability/blob/v1.0.0-rc.9/examples/english.md) | [v1.0.0-rc.9](https://github.com/bogzak/seo-indexability/releases/tag/v1.0.0-rc.9) |
| Which mug sizes need their own URLs, and where should the campaign link point? | [seo-canonicalization](https://github.com/bogzak/seo-canonicalization/blob/v1.0.0-rc.5/examples/english.md) | [v1.0.0-rc.5](https://github.com/bogzak/seo-canonicalization/releases/tag/v1.0.0-rc.5) |
| Which products disappear when we remove both sorting and pagination links? | [seo-faceted-navigation](https://github.com/bogzak/seo-faceted-navigation/blob/v1.0.0-rc.7/examples/english.md) | [v1.0.0-rc.7](https://github.com/bogzak/seo-faceted-navigation/releases/tag/v1.0.0-rc.7) |
| The redirect ends at HTTP 200. Can readers still download the promised PDF? | [seo-backlinks](https://github.com/bogzak/seo-backlinks/blob/v1.0.0-rc.5/examples/english.md) | [v1.0.0-rc.5](https://github.com/bogzak/seo-backlinks/releases/tag/v1.0.0-rc.5) |

## Pilot topics

| Question | Worked example | Release |
|---|---|---|
| Do both old manual links still lead to instructions for the right model? | [seo-site-migration](https://github.com/bogzak/seo-site-migration/blob/v0.1.0-rc.4/examples/english.md) | [v0.1.0-rc.4](https://github.com/bogzak/seo-site-migration/releases/tag/v0.1.0-rc.4) |
| Can a German reader reach the right language version and pickup location? | [seo-international](https://github.com/bogzak/seo-international/blob/v0.1.0-rc.4/examples/english.md) | [v0.1.0-rc.4](https://github.com/bogzak/seo-international/releases/tag/v0.1.0-rc.4) |
| What changes when an editor, advertiser and commenter link to the same URL? | [seo-outbound-links](https://github.com/bogzak/seo-outbound-links/blob/v0.1.0-rc.2/examples/english.md) | [v0.1.0-rc.2](https://github.com/bogzak/seo-outbound-links/releases/tag/v0.1.0-rc.2) |
| Can a visitor see the price before tapping, and when does it appear? | [seo-rendering](https://github.com/bogzak/seo-rendering/blob/v0.1.0-rc.5/examples/english.md) | [v0.1.0-rc.5](https://github.com/bogzak/seo-rendering/releases/tag/v0.1.0-rc.5) |
| Why does a search result show a different title or image? | [seo-search-appearance](https://github.com/bogzak/seo-search-appearance/blob/v0.1.0-rc.7/examples/english.md) | [v0.1.0-rc.7](https://github.com/bogzak/seo-search-appearance/releases/tag/v0.1.0-rc.7) |
| Does the product feed open the right variant at the advertised price? | [seo-product-data](https://github.com/bogzak/seo-product-data/blob/v0.1.0-rc.5/examples/english.md) | [v0.1.0-rc.5](https://github.com/bogzak/seo-product-data/releases/tag/v0.1.0-rc.5) |
| Where do visitors leave the form, and which orders can we confirm? | [seo-user-journeys](https://github.com/bogzak/seo-user-journeys/blob/v0.1.0-rc.11/examples/english.md) | [v0.1.0-rc.11](https://github.com/bogzak/seo-user-journeys/releases/tag/v0.1.0-rc.11) |
| Which landing pages lost search clicks after the release? | [seo-traffic-analysis](https://github.com/bogzak/seo-traffic-analysis/blob/v0.1.0-rc.15/examples/english.md) | [v0.1.0-rc.15](https://github.com/bogzak/seo-traffic-analysis/releases/tag/v0.1.0-rc.15) |

## Try an audit

> A sale page and its products link to each other. Check the paths from Home, try adding one link to the sale and show what a developer should retest.

For Codex or Claude Code, run this from your project and open a new session. Replace the repository name to pick another topic.

```sh
npx skills add bogzak/seo-internal-links --project --agent codex --agent claude-code
```

For a specific version, open its GitHub release above. Verify the ZIP or Markdown file against `SHA256SUMS`. The ZIP includes examples and any Python tools. For a chat, attach the Markdown edition and keep private URLs, customer records and credentials out of shared reports.

**Updating a manual installation?** Extract the ZIP into an empty folder. Save your changes outside the skills directory and move the previous copy out before installing the new one. Unpacking over an older version can leave files that have since been removed.

## Use a saved crawl

Follow the [two-page OpenLinx example](https://github.com/openlinx/openlinx/blob/main/docs/quickstart.md) to create a local SQLite file. Then use the [internal links guide](https://github.com/bogzak/seo-internal-links/blob/main/references/openlinx.md) to find which page linked to a URL and what the link said. You can inspect the saved data after stopping the local server.

## Writing and high-stakes decisions

- [SEO Text Factors](https://github.com/bogzak/seo-text-factors) connects a search query to concrete edits.
- [YMYL Site Audit](https://github.com/bogzak/ymyl-site-audit) checks what a visitor needs before a decision affecting health, finances or safety.
