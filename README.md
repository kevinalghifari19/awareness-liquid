# awareness-liquid

Phishing often comes from a profile with a stolen face. Staff can check it.

| | |
|---|---|
| Kind | Shopify theme section |
| Widgets | AI and deepfake detector widget |
| Audience | company staff |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Behaviour

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Limits

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

## Links

- For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.
- A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
