# GrindAlberto — Coaching Site

A fast, single-file landing page for a personal-training / online-coaching brand.
Zero build step, zero dependencies — just `index.html`.

Design decisions were grounded in the **ui-ux-pro-max** toolkit in this repo:

| Decision | Source (toolkit) |
| --- | --- |
| Dark OLED + Vibrant/Block-based style | `products.csv` → *Fitness/Gym App* |
| Palette (orange `#F97316` + green `#22C55E` on dark) | `colors.csv` → *Fitness/Gym App* + *Running & Cycling GPS* |
| Type: Barlow Condensed + Barlow | `typography.csv` → *Sports/Fitness* pairing |
| Section order (Hero → social proof → CTA) | `landing.csv` → *Hero + Testimonials + CTA* |
| Contrast, active nav state, reduced-motion | `ux-guidelines.csv` |
| Scroll-reveal stagger | `motion.csv` → *Stagger List (subtle)* |

## Preview locally

```bash
cd grindalberto
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy to Netlify

- **Drag & drop:** zip this `grindalberto/` folder and drop it on the Netlify dashboard, **or**
- **Git:** point Netlify at this repo and set **Publish directory** to `grindalberto`.

`netlify.toml` in this folder already sets the publish dir and sensible caching/security headers.

## Personalize before launch (search the file for `TODO`)

1. **Contact / booking** — replace `your@email.com` (two places in `index.html`, plus the footer) with your real email or a Calendly/booking link.
2. **Photos** — swap the two placeholder blocks (hero `.coach-card` and `#about .about-photo`) for real images of you coaching or lifting. Use optimized WebP.
3. **Real numbers** — update the stats band (`120+`, `7 yrs`, `15k+`, `98%`) and hero floating stats with your true figures.
4. **Real testimonials** — replace the three placeholder quotes in `#results` with genuine client wins (name + result + short quote). Never invent these.
5. **Pricing** — set your real plan names and prices in `#pricing`.
6. **Credentials** — update the `.creds` chips and About copy with your actual certifications.
7. **Social links** — point the footer Instagram / TikTok / YouTube icons at your profiles.

## Accessibility & performance notes

- All text meets WCAG AA contrast on the dark background.
- Motion respects `prefers-reduced-motion`; content is fully visible without JS.
- Keyboard-navigable with a skip link and visible focus rings.
- No external assets except Google Fonts (preconnected). Add `loading="lazy"` to any images you insert below the fold.
