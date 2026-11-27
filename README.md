# resume — Single-Source Resume & Application Kit

> One JSON → HTML + PDF + portfolio site. No duplication, pixel-identical output, Alpine-tested.

## TL;DR — For Your Job Note (Copy-Paste)

Pick one impactful line, not scattered bullets:

* **1-liner:** Single-source resume system — one `context.json` builds print-ready HTML and LaTeX PDF with identical layout, plus LaTeX cover letter + 3-page application kit.
* **3-liner:** Built universal pipeline `context.json` (JSON Resume 2.0) → `endpoint-ei` → `public/resume.html` + `public/resume.tex` → `pdflatex` → PDF. Designed liquid-glass header, Letter-page model, 2-column responsive layout. Extended with per-job `tex/` kit (cover letter / resume / combined application) and one-click deploy to `kierlindsay.ca`.
* **Tech bullet:** `Node.js` · `EJS` · `endpoint-ei` · `LaTeX/pdflatex/latexmk` · `HTML/CSS print` · `TikZ/eso-pic/tcolorbox/paracol` · `Alpine Linux`

## What This Solves

Before: 3 separate resumes (HTML, TeX, website) + manual copy-paste per application → drift and rework.
After: `context.json` is the only edit point → `npm run build` regenerates everything consistently.

## Quick Start

```sh
npm install
npm run build          # ei → HTML+TeX, then pdflatex → PDF
# npm run ei           # HTML + TeX only
# npm run pdf          # PDF only (requires TeX)

# Legacy TeX kit (per-job cover + resume)
sh tex/make.sh                  # all: coverletter.pdf + resume.pdf + application.pdf
sh tex/make.sh resume           # resume only
sh tex/make.sh cover            # cover letter only
sh tex/install_latex.sh         # Alpine: apk add texlive + latexmk

# Preview portfolio site
sh host.sh                      # HOST=0.0.0.0 PORT=3999 endpoint-ei --server kierlindsay
sh deploy.sh                    # cp public/* kierlindsay/img
```

## Directory Tree

```
.
├── context.json                 — single source of truth (JSON Resume 2.0, edit me)
├── package.json                 — scripts: ei / pdf / build, dep: endpoint-ei
├── deploy.sh                   — sync public/* → kierlindsay/img/
├── host.sh                     — preview server on :3999
│
├── src/                        — EJS templates rendered by endpoint-ei
│   ├── resume.html.ejs         — Letter sheet, glass header, 2-col grid, pill tags
│   └── resume.tex.ejs          — LaTeX mirror of HTML (same data, TikZ header)
│
├── public/                     — generated output (git-ignored build artifacts)
│   ├── resume.html             — built HTML resume
│   ├── resume.tex              — built LaTeX resume
│   └── resume.pdf              — built PDF (double pdflatex)
│
├── tex/                        — legacy scientific/programmer application kit (Alpine-tested)
│   ├── README.md               — full kit docs (this section is summarized below)
│   ├── config.tex              — identity + per-job fields (\JobTitle, \JobCompany, \HiringName)
│   ├── preamble.tex            — shared style: colors, sections, paracol, glass header
│   ├── cover-body.tex          — 1-page cover letter body
│   ├── resume-body.tex         — 2-page 2-column resume body
│   ├── coverletter.tex         — doc: cover letter (inputs preamble+config+cover-body)
│   ├── resume.tex              — doc: resume (inputs preamble+config+resume-body)
│   ├── application.tex         — doc: 3-page cover+resume combined
│   ├── make.sh                 — build: latexmk -pdf or fallback double pdflatex
│   └── install_latex.sh        — Alpine setup: apk add texlive/latexmk
│
├── kierlindsay/                — portfolio site (responsive, philipcdavis grid)
│   ├── index.html              — landing: intro, resume links, spotlights, experience
│   ├── style.css               — site styles + 6-col mobile-first grid
│   ├── img/                    — photos, screenshots, built resume.pdf/html copies
│   └── js/lazysizes.min.js     — lazy-load
│
├── co/                         — submodules / ops tooling
│   └── career-ops/             — vendored job-scraping toolkit (100+ ATS providers)
│
├── .gitignore                  — .env, .idea, node_modules
└── README.md                   — this file
```

## Docs Consolidated

### 1. Main pipeline (`src/` + `public/` + `context.json`)

* `context.json` holds `basics`, `skills[6]`, `knowledge`, `work[3]`, `projects[7]`, `education`, `interests`, `personal`, `references`.
* `src/resume.html.ejs` : Letter `@page`, centered glass header with single-line contact (`email • phone • address • profiles`), `cols: 1fr 2.05fr`, `pill`/`code` tags, print-safe gradients.
* `src/resume.tex.ejs` : LaTeX equivalent — `geometry` Letter, `eso-pic` page shade, `tcolorbox` pills, `paracol 0.33/0.67`, escaped via `esc()` helper.
* Generated files must not be hand-edited — header says `AUTO-GENERATED ... Edit context.json, rebuild`.

### 2. Legacy TeX kit (`tex/README.md` summarized)

Scientific / programmer-style kit, pdflatex-safe on Alpine:

* `coverletter.tex → coverletter.pdf` (1 page, per-job customizable)
* `resume.tex → resume.pdf` (2 pages, 2-column)
* `application.tex → application.pdf` (3 pages: cover + resume)

Shared: `config.tex` (personal + per-job `\def\JobTitle` etc.), `preamble.tex` (style), `cover-body.tex` / `resume-body.tex` (content).

Setup replicates `chorus/assesment` (Alpine): `sh install_latex.sh` → `apk add texlive texlive-latexrecommended texlive-latexextra latexmk`. Photo optional: drop `photo.jpg` → auto-clipped into header circle, else initials.

### 3. Portfolio site (`kierlindsay/README.md` summarized)

Fork of `philipcdavis/responsive-resume` — mobile-first 6-column grid, sections: `header` (hero image), `spotlight` (PLAN Map, TDL PWA, BullChat, U-nets, Asteroid Belt), `experience`, `skills`, `education`. Grid via `.row` + `.grid-2/.grid-3/.grid-4`. Custom blocks: Gallery, Testimonials, Spotlight, Education, Experience. Host via GitHub Pages or `host.sh`.

### 4. Career-ops (`co/career-ops/`)

Vendored toolkit with 100+ providers (lever, greenhouse, workday, etc.), ATS scraping, batch tailoring, and application artifact generation. Not required for resume build; kept as submodule tooling.

## Impact Lines — Ready for Applications

* Delivered PLAN Map (PostgreSQL/PostGIS + Leaflet + Node.js) with auth, user management, semi-automated module deployment; and TDL PWA (Service Workers, JWT, PouchDB) used in field 3+ years.
* Owns full stack: Alpine backends, EJS build systems, custom APIs, OpenAPI/JSON Schema, pm2, Apache2/Nginx, Docker, Cloudflare, DigitalOcean/GCP, CI/CD.
* 15+ years Linux, shell automation, spatial data, offline-first PWAs, ML vision (TensorFlow, OpenCV, U-nets) — strong troubleshooting + customer communication.

## License

ISC — see `package.json`. Portfolio template originally MIT by philipcdavis.
