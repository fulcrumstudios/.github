# Fulcrum Studios — New Project Launch Checklist

Use this repeatable 10-point playbook whenever shipping Project #4 through #50 so every launch looks polished, protects your privacy, and feeds back into the Fulcrum Studios flywheel.

## 1. Local Workspace & Git Identity
- Place the repo under `C:\Users\trevp\Projects\<slug>` so `~/.gitconfig` (`includeIf`) automatically commits as `Fulcrum Studios <hello@fulcrumstudios.dev>`.
- Verify before your first commit:
  ```powershell
  git config user.name   # Fulcrum Studios
  git config user.email  # hello@fulcrumstudios.dev
  ```

## 2. Repository Setup (`github.com/fulcrumstudios/<slug>`)
- Include `README.md` (with live URL + screenshot/GIF), `LICENSE` (`MIT` + third-party asset attributions if any), `SECURITY.md`, and `.github/ISSUE_TEMPLATE/`.
- Set GitHub description, homepage URL, repository Topics, and Social Preview image (`1200×630` PNG).

## 3. Domain & Hosting Tier (Cloudflare Pages / Workers)
- **Tier 1 (Default — $0 extra):** Deploy to Cloudflare Pages and bind `<slug>.fulcrumstudios.dev`.
- **Tier 2 (Graduated Flagship — ~$10–15/yr):** Only buy a dedicated domain on Cloudflare Registrar if the product serves a distinct consumer audience or gains sustained traction (like `satchel.tv`). Enable free Cloudflare Email Routing (`hello@`, `support@`, `privacy@`) → studio inbox.

## 4. Social Link Preview (`1200×630` PNG — Never SVG!)
- Export a crisp `1200×630` PNG (`public/og-preview.png` or `public/og-card.png`).
- Include `<link rel="canonical">`, `og:type`, `og:title`, `og:description`, `og:url`, `og:image` (`1200×630`), and `twitter:card="summary_large_image"` in `index.html`.
- Verify live unfurl in Discord, iMessage, or an OpenGraph preview checker.

## 5. Privacy Policy & Legal Basics
- Ship `public/privacy.html` documenting local storage, any optional accounts/cloud sync, zero ad tracking, and `privacy@fulcrumstudios.dev`.
- Add `public/terms.html` whenever a product offers user accounts, downloads, or cloud saves.

## 6. Cross-Project Flywheel Attribution
- Add a quiet footer link (or Credits modal link for calm/focused apps): `Built by Fulcrum Studios` → `https://fulcrumstudios.dev`.
- Never ship placeholder URLs (`https://ko-fi.com/`, `https://github.com/`); guard optional tip buttons behind non-empty config strings.

## 7. Add to Studio Portfolio Hub
- Add one entry to `C:\Users\trevp\Projects\fulcrumstudios-site\src\data\projects.json` and deploy `fulcrumstudios.dev`.
- Add one row to `fulcrumstudios/.github/profile/README.md`.

## 8. Pre-Launch Privacy & Security Hygiene
- Grep the repo & built `dist/` for personal names, emails, local paths (`C:\Users\...`), LAN IPs, and placeholder URLs.
- Run `npm run typecheck`, unit tests, and production build.
- Verify no personal PayPal link is attached to Ko-fi/tips (use Stripe with studio descriptor or GitHub Sponsors).

## 9. Launch Media (Low-Maintenance)
- Capture 1 crisp screenshot + 1 short (30–60s) demo video.
- Upload the demo once to YouTube (`@fulcrum_studios` / `@fulcrumdev`), then share a single clean post to X, Bluesky (`@fulcrumstudios.dev`), and 1–2 genuinely relevant Reddit/HN communities.

## 10. Post-Launch Triage
- Funnel bug reports and feature ideas to `github.com/fulcrumstudios/<slug>/issues` and `support@fulcrumstudios.dev`.
