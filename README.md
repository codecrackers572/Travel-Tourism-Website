# Meridian Trails — Travel Agency Landing Page

DecodeLabs Internship — Full Stack Development — Project 1: Responsive Frontend Interface

## What this is
A fully responsive landing page for a fictional travel agency, built with **pure HTML5, CSS3, and vanilla JavaScript** — no frameworks, per the project's requirements.

## Requirements met
- Semantic HTML5 landmarks: `header`, `nav`, `main`, `article`, `footer`
- Mobile-first responsive layout with breakpoints at 768px (tablet) and 1024px (desktop)
- CSS Grid for macro page layout (destination cards, skills grid), Flexbox for micro components (nav, tags, boarding-pass card)
- Fluid typography using `clamp()`
- Accessible mobile navigation (keyboard focus states, `aria-expanded`, skip link)
- `prefers-reduced-motion` respected
- No CSS or JS frameworks — fundamentals only

## Files
- `index.html` — page structure and content
- `style.css` — design tokens, layout, responsive rules
- `script.js` — mobile nav toggle and scroll-based active-link state

## How to run
No build step or server needed — just open `index.html` directly in a browser, or:
1. Import this folder into Replit as a static site (or any Node.js repl — it'll just serve the HTML)
2. Or host it for free on **GitHub Pages**: push this folder to a GitHub repo, then enable Pages in repo Settings → Pages → select the `main` branch

## Design tokens
- **Colors:** Mocha Mousse `#A5956F`, Ethereal Blue `#A0D4E0`, Moonlit Grey `#F2F0EA`, Ink `#3B352C`
- **Type:** Montserrat (headings), Roboto (body)
- **Signature motif:** dashed flight-route line with waypoint dots, echoing the travel theme
