# SE93 — Demo Site

- **Business:** SE93 (سي إي ٩٣) — contemporary jewellery house, Amman, Jordan
- **Category:** jewelry store
- **pitch_type:** site
- **Build date:** 2026-06-28
- **Demo URL:** https://aro-software.github.io/demo-se93/

## About this build
A single-page, static demo site (no backend, no build step). Arabic-first, full RTL
(`<html lang="ar" dir="rtl">`), with "SE93" kept as the Latin brand wordmark/monogram.
Editorial luxury art direction: warm paper + ink monochrome with a single champagne-gold
metallic accent, modern grotesk + Arabic display typography, generous whitespace.

### Sections
hero · نبذة (about) · المجموعات (collections) · المعرض (atelier/feature) ·
ساعات العمل والموقع (hours + Google Maps embed) · تواصل معنا (contact, WhatsApp CTA)

### Contact wiring
- WhatsApp CTA → https://wa.me/962772830866
- Phone → tel:+962772830866
- Map embed + directions → business Google Maps listing

### Notes / gaps
- The provided `assets/photo-1.jpg` is an off-brand clip-art event flyer (EV-charging
  promo with a cartoon car), **not** jewellery imagery. Featuring it would undermine the
  luxury pitch, so per the no-inventing/no-hotlinking rule the gallery/feature section was
  built as an image-free editorial monogram showcase instead. A real jewellery photo
  should be dropped into `assets/` and wired into the `#atelier` feature before send.

## Tech
- Local/inline CSS + vanilla JS only. Google Fonts (Cairo, IBM Plex Sans Arabic,
  Cormorant Garamond, Archivo).
- Motion: hero entrance, IntersectionObserver scroll-reveal, sticky condensing header,
  smooth-scroll nav, gentle parallax — transform/opacity only, `prefers-reduced-motion` safe.
- Mobile-first (375px), tap targets ≥44px, fluid `clamp()` type, no horizontal scroll.

---
Demo by ARO Solutions
