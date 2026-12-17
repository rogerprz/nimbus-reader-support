# Nimbus Reader legacy support site

Support and current policies now live at [readnimbus.com/support/](https://readnimbus.com/support/).

The GitHub Pages source in `docs/` redirects each legacy page to its matching canonical page:

- Support: https://readnimbus.com/support/
- Privacy: https://readnimbus.com/support/privacy/
- Terms: https://readnimbus.com/support/terms/
- Accessibility: https://readnimbus.com/support/accessibility/

GitHub Pages cannot configure per-page HTTP 301 redirects here, so the shared `migrated` layout
uses an immediate meta refresh, a canonical link, and a visible fallback link. Markdown policy
bodies are retained for history but the redirect layout does not render them. Publish future
support and policy changes in `nimbus-hub/content/support/`.

These redirects take effect only after the changes are committed, pushed, and GitHub Pages is
redeployed. Keep Pages configured to publish from the `docs/` directory.
