# Nakula Labs website — nakulabs.web.id

Static site, no build step. Push to `main` on GitHub → Cloudflare Worker `nakulabs-web` deploys in ~1–2 min. Never upload files manually.

Nakula Labs = the owner's graphic design brand: logos, key visuals, social media design, photo editing (still images only). Keep 3D/motion/video (ARA Studio) and AI video (Dysa Yulia) out of this site.

## Pages
| File | What it is |
|---|---|
| `index.html` | Home: logo, hamburger sidebar menu, three category cards (Logofolio, Key Visual, Social Media) |
| `logofolio.html` | Logo slider with category tabs (Mascot, Playful, Minimalist, Corporate, Wedding) |
| `social-media.html` | Social media design portfolio |
| `coming-soon.html` | Placeholder used by Key Visual |

## Conventions
- Tailwind via CDN (`cdn.tailwindcss.com`) + small inline `<script>` per page. Images hosted on i.ibb.co.com.
- Cards must stay visible on phones (no `hidden md:flex`); the home page scrolls on mobile.
- Every page ends with the floating "Chat WhatsApp" button → `https://wa.me/6282298344330`.
- Keep pages light for old phones.
