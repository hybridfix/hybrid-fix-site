# hybrid-fix.com

Static site for **Hybrid-Fix Chicago** — Toyota/Lexus hybrid battery reconditioning service.

## Stack
- Plain HTML + inline CSS (no build step needed)
- Cloudflare Pages hosting (auto-deploys from `main`)
- Domain: hybrid-fix.com (registered at GoDaddy, DNS on Cloudflare)
- Fonts: Google Fonts (Manrope, DM Serif Display)

## Local preview
```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying
Every push to `main` triggers a Cloudflare Pages build → live within ~30s.

## Contact form / lead intake
Form submissions POST to a Cloudflare Worker (`worker/form-handler.js`) which:
1. Validates input
2. Sends Telegram alert to `@HybridFixBot` chat
3. Returns a thank-you JSON response

Voice intake (calls) is handled separately via Twilio → Vapi voice agent. See `/projects/hybrid-fix/playbook.md` for qualification rules.
