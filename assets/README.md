# Profile artwork and data

- `header.svg` / `footer.svg`: generated for Olimjon Tojiboev with the public [capsule-render](https://github.com/kyechan99/capsule-render) image service.
- Icons, dividers, workflow graphic and milestone tiles: original SVG artwork created for this profile.
- `contribution-snake.svg`: original animated visualization of publicly visible GitHub calendar cells, captured on 2026-11-25. It is a dated snapshot, not a live metric or an earned award.
- GitHub statistics/streak/language cards and the live calendar in the README are external image services displaying public data. Their availability and caching are independent of this repository.

No paid service, API credential, private GitHub token, browser session, private contribution query or scheduled workflow is needed by these assets.

Premium redesign: `pro-hero.svg`, `pro-footer.svg`, `pro-divider.svg` and the four `project-*.svg` covers are original vector illustrations. Covers are conceptual artwork, not application screenshots. Blue, violet and teal form a shared palette. Legacy wave artwork remains available but is no longer used in the README.

`social/*.svg`: original Instagram, Facebook and LinkedIn profile cards with brand-colored icons, gentle CSS animation and reduced-motion support. No scripts, remote resources or tracking are embedded.

## Local checks

Run `python3 scripts/check_profile.py` from the repository root (Python 3.9+). This network-free check validates image alt attributes, local asset paths, local SVG XML structure and the current banner/footer descriptions in both README languages. SVG checks detect malformed XML and incorrect root elements; they do not replace a browser visual review. Empty alt text is allowed for decorative images.

Validator regression tests: `python3 -m unittest discover -s scripts -p 'test_*.py' -v`. GitHub Actions runs both checks on main pushes and pull requests with read-only repository permissions. No packages, provider credentials or AI requests are needed by the checks.
