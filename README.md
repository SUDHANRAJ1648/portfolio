# Sudhan Raj M — 3D Developer Portfolio

An immersive, single-page developer portfolio built with **HTML5, CSS3, vanilla JavaScript, Three.js, GSAP and ScrollTrigger**. The homepage opens on an editorial, Lando Norris-inspired hero rebuilt in the site's dark palette: a near-black canvas, oversized Anton typography, a cyan-to-blue accent plate (`linear-gradient(100deg, #1d7fff, #22d3ee)`), animated curved lines and a static cut-out portrait of Sudhan Raj M filling a tall arch frame with a cyan/blue studio gradient. Everything is rendered locally - no build step, no framework and no external runtime dependencies.

---

## 1. What's inside

| Section | Highlights |
| --- | --- |
| **Hero** | Editorial dark hero sharing the site palette (`--bg` `#040711`, `--text`, `--muted`, `--cyan`, `--blue`): oversized Anton name split over two lines, a cyan-to-blue accent plate behind `RAJ M`, abstract animated curved-line field, static cut-out portrait filling a tall arch frame with a cyan/blue studio gradient, an oversized ghost watermark tucked behind the portrait, vertical social rail, a ticker band matched to the tech marquee, and GSAP masked line reveal + ScrollTrigger parallax |
| **About** | Lazy-loaded 3D icosahedron profile object, tilt/spotlight card, factual intro and quick facts |
| **Skills** | Frontend, Backend, Database and Programming cards with hover tilt and brand chips |
| **Work** | Four projects with interactive 3D CSS previews, category filters and accessible case-study modals |
| **Coding** | LeetCode + GitHub profile links, syntax-highlighted code window, honest "no invented stats" note |
| **Journey** | Education, hackathon and cricket awards, technical symposium, NSS/NCC and certifications timeline |
| **Contact** | Email + copy-to-clipboard, social cards, validated form that opens a pre-filled email, futuristic orb |

### Projects included

1. **RentMate** — rental payments, receipts, maintenance requests, owner communication.  
   Live: <https://rentmate-pee5.onrender.com>
2. **Smart Examination Hall Seating Management** — automatic seating, Excel uploads, hall capacity, anti-cheating constraints, roll-number search, invigilator reports.
3. **Smart Library Management System** — unique QR per book copy, issue/return, student/librarian roles, fine calculation, QR tracking.
4. **AI-Based Blood Bank Management System** — availability tracking, hospital requests, nearby emergency donor discovery, QR donor info.

> GitHub buttons are intentionally shown only for the profile and the one public live project — no fake repository links are used.

---

## 2. File structure

```
portfolio/
├── index.html                          # All markup, content, SEO metadata, SVG sprite
├── style.css                           # Design system, layout, animations, responsive rules
├── script.js                           # Loader, nav, cursor, tilt, filters, modal, form, GSAP
├── three-scene.js                      # Hero workstation + About object (Three.js r128)
├── assets/
│   ├── my-photo.png                    # Cut-out portrait (transparent PNG) used by the hero
│   ├── favicon.svg
│   ├── resume/
│   │   ├── Sudhan_Raj_M_Resume.pdf     # Single-page A4 resume (Download Resume target)
│   │   └── Sudhan_Raj_M_Resume.html    # Printable source of the PDF
│   └── vendor/
│       ├── three.min.js                # Three.js r128 (local, no CDN)
│       ├── gsap.min.js                 # GSAP 3.12.5
│       └── ScrollTrigger.min.js        # GSAP ScrollTrigger
└── README.md
```

No bundler, package manager or build command is required. Open the folder and it runs.

---

## 3. Run it locally in VS Code

### Option A — VS Code Live Server (recommended)

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Install the **Live Server** extension (Ritwick Dey).
3. Open the project folder:
   `File → Open Folder… → C:\Users\ADMIN\portfolio`
4. Right-click `index.html` → **Open with Live Server**.
5. The site opens at `http://127.0.0.1:5500`.

### Option B — built-in Python server

```powershell
cd C:\Users\ADMIN\portfolio
python -m http.server 4173
```

Then open <http://localhost:4173>.

### Option C — Node

```powershell
cd C:\Users\ADMIN\portfolio
npx serve .
```

> Use a local server rather than double-clicking `index.html`. The PDF download and relative asset paths behave correctly over `http://`, and it matches production hosting.

---

## 4. Deploy to GitHub Pages

1. Create a new repository on GitHub, e.g. `portfolio`.
2. In the project folder:

   ```powershell
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/SUDHANRAJ1648/portfolio.git
   git push -u origin main
   ```

3. In the repository: **Settings → Pages**.
4. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save and wait for the deployment notice.
6. Your site will be live at:
   `https://SUDHANRAJ1648.github.io/portfolio/`

All asset paths are relative, so GitHub Pages project sites work without changes.

---

## 5. Deploy to Vercel

### From the dashboard

1. Push the project to GitHub (see above).
2. Go to <https://vercel.com/new> and import the repository.
3. Configure the project:
   - **Framework Preset:** Other
   - **Build Command:** *(leave empty)*
   - **Output Directory:** `.` *(or leave empty)*
   - **Install Command:** *(leave empty)*
4. Click **Deploy**. Each push to `main` redeploys automatically.

### From the CLI

```powershell
npm i -g vercel
cd C:\Users\ADMIN\portfolio
vercel
vercel --prod
```

Because the site is fully static, Vercel serves `index.html` directly with no configuration file needed.

---

## 6. Editing content

| What to change | Where |
| --- | --- |
| Name, hero copy, CTAs | `index.html` → `<section id="home">` |
| About text and quick facts | `index.html` → `<section id="about">` |
| Skills | `index.html` → `<section id="skills">` |
| Projects, features, stacks, live URLs | `index.html` → `<section id="work">`; modal copy in `script.js` → `projects` object |
| Coding profile links | `index.html` → `<section id="coding">` |
| Education, awards, certifications | `index.html` → `<section id="journey">` |
| Email address | Search `sudhanraj1648@gmail.com` in `index.html`, `script.js` and the resume files |
| Social links | `index.html` header, contact and footer; update the JSON-LD `sameAs` block too |
| Resume PDF | Replace `assets/resume/Sudhan_Raj_M_Resume.pdf` (keep the same filename) |
| Hero portrait | Replace `assets/my-photo.png` (transparent PNG, portrait ratio ≈ 860 × 1116). Keep the filename so the HTML does not change |
| Portrait size and placement | `style.css` → `.hero--nori .hero__portrait` (`--ph`) and `.hero--nori .hero__portrait-wrap` (`top`, `right`) |
| Portrait arch frame | `style.css` → `.hero--nori .hero__portrait` (`--arch-radius`), `.hero--nori .hero__arch` (studio gradient, edge shadow) and `.hero--nori .portrait__stage` (same clip radius) |
| Colours, spacing, fonts | `style.css` → `:root` custom properties |
| 3D scene tuning | `three-scene.js` → `initAbout()` (the homepage hero is intentionally type-led and skips `initHero()`) |

---

## 7. Features and behaviour

- **Loader** with progress, plus a 5-second safety net so it can never trap the page.
- **Scroll progress bar** and active-section navigation highlighting.
- **Custom cursor** with contextual labels on desktop fine-pointer devices only.
- **GSAP reveal animations** with `once: true` ScrollTriggers and an IntersectionObserver fallback.
- **3D tilt and spotlight** on skill cards, project previews and the code window.
- **Editorial hero**: the Lando-inspired layout rebuilt in the site's dark theme and scoped to `.hero--nori`. Colours come straight from the `:root` tokens (`--bg`, `--text`, `--muted`, `--cyan`, `--blue`, `--line`) plus `--ink-on-accent` for text on accent fills, so the hero is the same continuous `#040711` surface as the rest of the page - no light/dark seam at the top, at the ticker or at the hero-to-marquee boundary. The name is set in Anton at up to 330 px, split into two masked lines that slide up on load, with the cyan-to-blue plate behind `RAJ M`. An SVG field of curved lines drifts with the pointer and parallaxes on scroll. The fixed header, nav links, CTA and custom cursor keep their normal dark styling the whole way down (the old light-mode inversion was removed), and every section background is a transparent edge-fading gradient over `body`, so About, Skills, Work, Coding, Journey and Contact flow together with no visible bands.
- **Hero watermark**: an oversized Anton ghost of `SUDHAN RAJ M` sits in a faint hairline behind the portrait. Its layer owns a stacking context at z-index 0, the portrait container sits at z-index 3 and the headline and CTAs at z-index 4, so the photo always covers the letters and nothing ever paints across the face or shirt. The layer is decorative (`aria-hidden`, no pointer events, excluded from print), keeps the dark palette, and is hidden below 1181 px where the hero stacks and has no shared plane.
- **Static arch portrait**: a background-free cut-out of Sudhan fills a tall arch frame - a full-height stage clipped to the same `--arch-radius` as the frame - with a pale-cyan-to-deep-blue studio gradient behind it. The frame crops the shoulders at the sides and the base, the head clears the curve, and the photo sits at roughly 80% of the viewport height (capped by `--ph`), its optical centre lined up with the headline block on desktop. It keeps the soft specular highlight, layered drop shadows and an inner vignette, while the ambient aura and curved-line field drift a few pixels with the pointer. There is no rotation, no tilt and no hover-to-pause. On tablets and phones it stacks below the headline with the same frame.
- **Project filters** (All / Platforms / Systems) and **case-study modal** with focus trapping, Escape-to-close and focus restoration.
- **Contact form** validates name, email and message, then opens a pre-filled `mailto:` message. Nothing is sent to a third party.
- **Reduced motion**: all animation loops are skipped, the name lines, ticker and dashed curve animation stop, content is revealed immediately, the custom cursor is disabled and Three.js renders a single static frame.
- **No WebGL**: `supportsWebGL()` adds `.no-webgl`; the homepage hero is pure CSS/SVG and needs no WebGL at all, while the About object falls back to a static state.
- **No GSAP**: `.no-gsap` keeps all critical text visible.
- **No JavaScript**: a `<noscript>` rule hides the loader and reveals all content.

---

## 8. Testing checklist

Verified locally with Chrome DevTools Protocol from 320 to 2560 px wide, including 390 × 844, 768 × 1024, 1100 × 800, 1366 × 768, 1440 × 900, 1920 × 1080 and 2560 × 1440:

- [x] No console errors, warnings or uncaught exceptions
- [x] No horizontal scrolling at any breakpoint
- [x] All internal anchors resolve to real sections
- [x] No broken images or missing assets
- [x] Hero entrance animation completes; name lines, tagline, CTAs, meta, portrait and social rail are visible
- [x] About 3D profile object initialises and renders while the hero stays CSS/SVG only
- [x] Portrait stays upright (no rotation, tilt or hover-to-pause)
- [x] Portrait is centred on the headline block on desktop and stacks below it on small screens
- [x] Arch frame and photo share one silhouette: the head clears the curve, shoulders and shirt are cropped by the sides and base
- [x] Hero watermark stays strictly behind the photo and the status chip stays legible above the arch at 981-1180 px
- [x] Portrait cut-out keeps the original face pixels (background/edge only, no generative edits)
- [x] Project filters show the correct 2 of 4 cards per category
- [x] Case-study modal opens, populates (title, 4–6 highlights, stack, actions) and closes with Escape
- [x] Contact form blocks empty/invalid submissions and reports field-level errors
- [x] Mobile menu opens, locks scroll, moves focus and closes with Escape
- [x] Download Resume returns the generated PDF
- [x] `prefers-reduced-motion: reduce` disables motion and reveals all content
- [x] WebGL-disabled fallback displays the CSS laptop and keeps all text visible

### Manual checks worth repeating after edits

1. Open the site on a real phone and a laptop.
2. Tab through the page — the focus ring should always be visible.
3. Click **View My Projects**, both contact CTAs and the live RentMate link.
4. Submit the contact form with an invalid email, then a valid one.
5. Toggle "Reduce motion" in your OS accessibility settings and reload.

---

## 9. Browser support

- Chrome / Edge / Firefox / Safari — current versions
- WebGL 1 fallback is built in; older devices get the static CSS laptop
- `100svh` is used for mobile viewport height with a `min-height` fallback

---

## 10. Credits

- [Three.js](https://threejs.org/) r128 — MIT
- [GSAP](https://greensock.com/gsap/) 3.12.5 + ScrollTrigger — standard "no charge" license
- Fonts: Space Grotesk and JetBrains Mono via Google Fonts, plus Anton for the hero name layers

All content, project descriptions and claims belong to Sudhan Raj M.
