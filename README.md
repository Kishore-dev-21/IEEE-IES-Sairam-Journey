# IEEE IES Sairam Student Branch Chapter -- Journey 2023 to 2026

An immersive, scroll-driven 3D web showcase documenting the events, leadership, milestones, and impact of the **IEEE Industrial Electronics Society (IES) Student Branch Chapter** at **Sri Sairam Engineering College, Chennai**, spanning four years from **2023 to 2026**.

**Live Production Site:** [https://ieee-ies-sairam-journey.web.app](https://ieee-ies-sairam-journey.web.app)

---

## Table of Contents

- [Overview](#overview)
- [Chapter Snapshot](#chapter-snapshot)
- [Interactive Architecture and Visual Design](#interactive-architecture-and-visual-design)
- [Section-by-Section Walkthrough](#section-by-section-walkthrough)
- [Chapter Leadership and Team](#chapter-leadership-and-team)
- [Complete Event Archive (2023--2026)](#complete-event-archive-2023--2026)
- [Achievements and IEEE IES Funding](#achievements-and-ieee-ies-funding)
- [Repository Structure](#repository-structure)
- [Local Preview and Firebase Deployment](#local-preview-and-firebase-deployment)
- [Credits](#credits)

---

## Overview

`IEEE_IES_Sairam_Journey.html` is a self-contained single-file web application (~9.17 MB) built for the IEEE IES Student Branch Chapter at Sri Sairam Engineering College, Chennai. Every event write-up, leadership profile, achievement report, stylesheet, script, and embedded image asset is packaged into a single portable HTML document and deployed directly to Firebase Hosting under project `ieee-ies-sairam-journey`.

Rather than a static brochure, scrolling through the page pilots a WebGL camera through a 2,600-unit 3D ring tunnel rendered with Three.js, passing glowing geometric structures, particle streams, floating event photographs, and sculpted year markers (`2023`, `2024`, `2025`, `2026`).

---

## Chapter Snapshot

| Metric | Value | Notes |
| --- | --- | --- |
| Documented Events | 28 | 14 in 2023, 8 in 2024, 5 in 2025, 1 in 2026 |
| Active Span | 2023--2026 | Four academic/calendar years of chapter activities |
| IEEE IES SBC Funds | 3 | `$1000` (LA Fund), `$679.00`, and `$456.7` |
| Team Roster Metric | 29 | Displayed in hero/footer counters (32 role entries across 4 groups) |
| Embedded Photo Assets | 206 | Base64 WebP images in `#im` plus 2 header PNG logos (208 total) |
| 3D Ring Highlights | 14 | Interactive drag-to-spin gallery cards |
| 3D Tunnel Photo Cards | 14 | Framed floating photographs positioned along the WebGL tunnel |

---

## Interactive Architecture and Visual Design

### 1. Scroll-Driven 3D WebGL Tunnel (`Three.js r128`)
- **Full-Viewport Canvas (`#gl`)**: Fixed WebGL renderer with exponential fog (`FogExp2`, `#05060b`), capped device pixel ratio (`<= 1.6`), and an automatic fallback hiding the canvas if WebGL initialization fails.
- **2,600-Unit Tunnel Geometry**:
  - Concentric glowing full and partial ring outlines in gold (`#f4b93e`), amber (`#a07a2a`), and teal-cyan (`#2fb3a3`) rotating in alternating directions.
  - Additive-blended spark field (`1,100` particles on desktop, `500` on viewports under `700px` wide) plus a `1,500`-point helical golden stream.
  - `14` framed floating photo planes (`D.tun`) loaded from the embedded asset store.
  - `46` rotating wireframe polyhedra (icosahedra, octahedra, cubes) and `13` deeper tunnel feature clusters (torus knots, triple gyroscopic rings, Fibonacci point spheres, nested icosahedra, and tori) that fade in past the hero fold.
  - `3` opening wireframe gems flanking the hero section and `4` canvas-textured 3D year numeral sprites (`2023`--`2026`) aligned dynamically to each year section's scroll offset.
- **Camera Physics**: Scroll position maps directly to camera depth (`Z = -p * 2600`) with damped easing, velocity-responsive field of view (`72` deg up to `86` deg), and pointer-driven parallax (`X`, `Y`, and subtle Z-roll).

### 2. Visual System and Micro-Interactions
- **Palette and Typography**: Obsidian dark theme (`#05060b` / `#040812`) with gold (`#f4b93e`) and teal-cyan (`#2fb3a3`) accents, pairing `Unbounded` display headings with `Figtree` body typography via Google Fonts.
- **3D Perspective Cards and Glow**: Event and achievement cards tilt in 3D (`--rx`, `--ry`) on pointer move with a cursor-tracking radial spotlight (`--gx`, `--gy`) and staggered `IntersectionObserver` entrance animations.
- **Sticky Navigation and Scroll Progress**: Fixed top header displaying IEEE IES and Sri Sairam Engineering College logos, active-section scroll-spy pills (`About`, `Team`, `2023`, `2024`, `2025`, `2026`, `Achievements`), and a top gradient progress indicator (`#bar`).

### 3. 3D Photo Ring, Report Modal, and Lightbox
- **3D Carousel Ring (`#moments`)**: `14` chapter photographs arranged in a CSS `preserve-3d` cylinder (`perspective: 1500px`). Supports pointer drag spinning with inertia, automatic idle drift, and click-to-zoom inspection.
- **Event and Achievement Modal (`#md`)**: Accessible dialog (`role="dialog"`, `aria-modal="true"`) rendering the complete event report or achievement write-up, metadata chips (date, category, venue, participation), and clickable photo gallery.
- **Full-Screen Image Lightbox (`#lb`)**: Supports cycling through multi-photo galleries with on-screen controls and keyboard shortcuts (`ArrowLeft`, `ArrowRight`, `Escape`).

### 4. Performance and Accessibility
- **Self-Contained Data Layer**: Event details, team rosters, about sections, and achievement write-ups live in `<script type="application/json" id="d">`; all `206` photo textures are stored in `<script type="application/json" id="im">`.
- **Lazy Hydration**: `IntersectionObserver` (`rootMargin: '400px'`) populates `img[data-i]` sources on demand for cards, galleries, the 3D ring, and the footer marquee.
- **Reduced Motion Support**: Respects `prefers-reduced-motion: reduce` across CSS and JavaScript, disabling WebGL camera velocity zoom, particle drift, card tilt, marquee animation, and counter roll-ups while keeping all content accessible.
- **Focus and Safe-Area Handling**: Restores keyboard focus to the triggering card/button when closing modals and applies `env(safe-area-inset-*)` padding for notched mobile viewports.

---

## Section-by-Section Walkthrough

1. **Hero (`#top`)**: Layered 3D headline (*"Our Journey of Excellence"*), `2023 -- 2026` timeline marker, animated chapter metrics (`#st`), and the framed Student Branch Chapter crest (`#hv`).
2. **About the Chapter (`#about`)**: Four glassmorphism cards detailing:
   - *Our Institution* (Sri Sairam Engineering College)
   - *About the IES Chapter*
   - *Vision of the IES Chapter*
   - *About IEEE*
3. **The People Behind the Chapter (`#team`)**: Structured portrait grid grouped into Chief Patrons and Advisors, Office Bearers, Magic Members, and Scope Members.
4. **Year-by-Year Event Chronicles (`#y2023`, `#y2024`, `#y2025`, `#y2026`)**: Chronological sections with tilted 3D year numerals and interactive cards that open full event reports and photo galleries.
5. **The Chapter 3D Photo Ring (`#moments`)**: Interactive 3D cylindrical photo ring showcasing chapter moments.
6. **Achievements (`#achievements`)**: Six achievement and IEEE IES SBC funding cards with expandable full write-ups and zoomable posters/photos.
7. **Footer**: Closing statement (*"Where innovation meets humanity."*), dual-track infinite photo marquee (`#mq`), summary counters (`#st2`), and chapter/developer attribution.

---

## Chapter Leadership and Team

### Chief Patrons and Advisors
| Name | Role |
| --- | --- |
| Dr. Sai Prakash Leo Muthu | CEO & Chairman |
| Dr. J Raja | Principal |
| Dr. S. Subha | IEEE SB Counsellor |
| Ms. S. Gayathri | IEEE IES SBC Advisor |

### Office Bearers
| Name | Role |
| --- | --- |
| Mr. Reshmen R A | Chair Person |
| Mr. Sarveshwar S | Chair Person |
| Mr. Akilan A | Vice Chair Person |
| Mr. Manoranjithan | Vice Chair Person |
| Ms. Ezhil M | Secretary |
| Mr. Ranjith K | Secretary |
| Ms. Hemna Gangadaran | Treasurer |
| Mr. Abishek E | Treasurer |
| Ms. Prathiksha S M | Web Master |
| Mr. Kishore S | Web Master |
| Mr. Akshaykumar | Technical Lead |
| Mr. Sujin Ram U S | Admin Assist |
| Ms. Prathicksha J K | Admin Assist |

### Magic Members
| Name | Role |
| --- | --- |
| Mr. Srikanth M | Mastermind |
| Ms. Ezhil M | Mastermind |
| Mr. Joel John | Advocate |
| Mr. Johnson E | Advocate |
| Mr. Prahaladhan J | Guide |
| Mr. Krithik Munusamy | Guide |
| Mr. Akilan A | Influencer |
| Ms. Palaparthi Nandini | Influencer |
| Ms. Shivani K | Communicator |
| Ms. Jessy Abi Doss A | Communicator |

### Scope Members
| Name | Role |
| --- | --- |
| Dr. G. Prakash | Strategist |
| Dr. G. Ravi | Captain |
| Mr. S. Surenderanath | Organiser |
| Ms. S. Gayathri | Propagator |
| Dr. R. Ashok Gandhi | Executor |

---

## Complete Event Archive (2023--2026)

### 2023 -- Orientations, Talks, and First Boot Camps (14 Events)
| Date | Event | Photos |
| --- | --- | --- |
| 4 and 8 May 2023 | Voice of the Brain | 4 |
| 24 May 2023 | IEEE App (Mobile) | 1 |
| 29 May 2023 | Perks of Being an IEEE Member | 2 |
| 5 June 2023 | IEEE Learning Network | 6 |
| 6 June 2023 | IEEE SIGHT | 1 |
| 7 June 2023 | IEEE Societies, Councils and Communities | 1 |
| 8 June 2023 | IEEE Member Benefits Bulletin | 1 |
| 9 June 2023 | IEEE TV and Newsroom | 1 |
| 16 June 2023 | Talkathon: Power Amplifiers | 1 |
| 10 July 2023 | IoT Using Raspberry Pi | 6 |
| 19 September 2023 | Arduino Unleashed | 4 |
| 6 October 2023 | Role of IoT in Healthcare Application | 4 |
| 27 Nov to 1 Dec 2023 | Embedded System and IoT with Raspberry Pico and NodeMCU | 1 |
| 13 December 2023 | Secure and Efficient Edge Computing in High Performance IoT | 7 |

### 2024 -- Distinguished Lectures, Workshops, and First IES Day (8 Events)
| Date | Event | Photos |
| --- | --- | --- |
| 28 and 29 Feb 2024 | Boot Camp Series III: Automation and 3D | 5 |
| 7 March 2024 | Deep Learning for Massive MIMO Hybrid Beamforming | 8 |
| 15 April 2024 | Exploring Opportunities in Higher Education Abroad | 6 |
| 3 May 2024 | Hands-on Session on Wireless Sensor Networking Tools | 1 |
| 9 May 2024 | IEEE Membership Drive: Quiz Competition | 1 |
| 1 August 2024 | Mastering Robotics: Embedded Electronics to Robot Demonstration | 9 |
| 28 August 2024 | The Synergy of AI and Industry 4.0 | 16 |
| 5 and 6 Nov 2024 | EVOEDGE: IES Day 2024, First Edition | 30 |

### 2025 -- Web Development, Amplifiers, Awareness Drives, and IES Day 2 (5 Events)
| Date | Event | Photos |
| --- | --- | --- |
| 19 March 2025 | Web Wonders Workshop on Web Development | 5 |
| 25 April 2025 | Large Signal Amplifiers and Their Applications | 12 |
| 20 September 2025 | IEEE Regions and Membership Benefits | 2 |
| 25 September 2025 | IEEE IES Awareness Campaign for First-Year Students | 1 |
| IES Day, second edition | EVO EDGE 2.0 | 15 |

### 2026 -- ZENTRIX Hackathon and Global Recognition (1 Event)
| Date | Event | Photos |
| --- | --- | --- |
| 5 and 6 October 2026 | ZENTRIX '26: 12-Hour Hackathon | 15 |

---

## Achievements and IEEE IES Funding

1. **IEEE IES SYP Congress 2026 Representation & Travel Grant -- Mr. Pavithran M**
   - Selected to represent the IEEE IES Student Branch Chapter, Sri Sairam Engineering College, at the **IEEE IES Student & Young Professional Congress 2026** in **Rio de Janeiro, Brazil** (13--15 August 2026).
   - Awarded the **IEEE IES Travel Grant (up to USD 1,600)** in recognition of chapter leadership and contributions.
2. **Second Prize -- Poster Presentation, IEEE IES SYP Congress 2024**
   - Awarded to **Sai Sunil Kumar RK (CSBS)** and **Godwin Joe V A (ECE)** for their Section and Student Branch Chapter poster presentation at the IEEE IES Student & Young Professional Congress 2024, acknowledged by Prof. Milos Manic (President, IEEE IES) and Dr. Antonio Luque.
3. **IEEE IES Ambassadors Program 2025 -- Madras Section**
   - **Mr. Pavithran M**, **Mr. Harikrishnan M**, and **Mr. R. Aaditya Shyambarish** were selected as IEEE Industrial Electronics Society (IES) Ambassadors for the Madras Section 2025.
4. **IEEE IES Student Branch Chapter (SBC) Funds Received**
   - **SBC LA Fund of `$1000`**
   - **SBC Fund of `$679.00`**
   - **SBC Fund of `$456.7`**

---

## Repository Structure

```text
.
├── IEEE_IES_Sairam_Journey.html   # Master self-contained application (HTML, CSS, JS, JSON data, embedded images)
├── public/
│   └── index.html                 # Firebase Hosting entry file (byte-for-byte copy of IEEE_IES_Sairam_Journey.html)
├── firebase.json                  # Firebase Hosting config (public directory, ignores, SPA rewrite to /index.html)
├── .firebaserc                    # Default Firebase project alias (ieee-ies-sairam-journey)
├── .gitignore                     # Excludes local .firebase/ cache and OS temporary files
└── README.md                      # Project documentation
```

---

## Local Preview and Firebase Deployment

### Local Preview
Because all event data, styles, and image assets are embedded directly in the HTML document (with only Google Fonts and `three.min.js` loaded from CDN), you can preview the site in two ways:

1. Open `IEEE_IES_Sairam_Journey.html` directly in any modern browser.
2. Or serve the `public/` directory locally using Firebase CLI:
   ```bash
   firebase serve --only hosting
   ```

### Updating and Deploying to Firebase Hosting
Whenever you update `IEEE_IES_Sairam_Journey.html`, sync the change to `public/index.html` and redeploy:

```powershell
Copy-Item IEEE_IES_Sairam_Journey.html public/index.html -Force
firebase deploy --only hosting --project ieee-ies-sairam-journey
```

`firebase.json` is configured with:
- `"public": "public"`
- `"rewrites"` routing `**` to `/index.html`

---

## Credits

- **Chapter**: IEEE Industrial Electronics Society (IES) Student Branch Chapter, Sri Sairam Engineering College, Chennai
- **Period Covered**: 2023--2026
- **Website Development**: Kishore S, Web Master, IEEE IES Sairam Student Branch Chapter
