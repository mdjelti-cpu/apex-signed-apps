# APEX Signed Apps

Single-page iOS over-the-air (`itms-services://`) app install gateway. Give it an HTTPS `.plist` manifest URL in the query string and it triggers the iOS installation prompt automatically, with a clean manual install button when Safari blocks automatic redirects.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" width="100%" alt="How APEX Signed Apps routes ?m=, &app=, and &color= query parameters into an itms-services iOS install card">
</picture>

## Quick Start

The gateway is hosted statically on GitHub Pages — no build step or server required:

```text
https://mdjelti-cpu.github.io/apex-signed-apps/?app=MyApp&color=%23229ED9&m=https://example.com/manifest.plist
```

Open a link shaped like the URL above in **Safari on iOS**:
1. If `m` begins with `https://`, the page immediately redirects to `itms-services://?action=download-manifest&url=<encoded-m>`, prompting iOS to install the signed app.
2. If the system prompt does not open automatically, tapping the **Install MyApp** button triggers the same `itms-services://` link directly.

## Query Parameters

| Parameter | Required | Default | Description |
|---|---|---|---|
| `m` | Yes | `""` | Full `https://` URL pointing to your Apple OTA `.plist` manifest. Non-HTTPS values are ignored for safety and iOS compatibility. |
| `app` | No | `"App"` | Name shown in the heading and button (`Install <app>`). |
| `color` | No | `"#229ED9"` | CSS colour applied to the install button. Encode `#` as `%23` in URLs (for example, `%23229ED9`). |

## What It Does — and Does Not Do

- **Does:** Validate that `m` starts with `https://`, URI-encode the manifest URL into an `itms-services://` download-manifest link, update the card title and accent colour, and work from a single 37-line `index.html` with zero external dependencies.
- **Does not:** Sign `.ipa` binaries, generate `.plist` manifests, or host app payloads. Your `.ipa` and `manifest.plist` must already be signed with an Apple certificate and served over HTTPS.

## Author

Made by [Djelti Mohamed El Amine](https://github.com/mdjelti-cpu).
