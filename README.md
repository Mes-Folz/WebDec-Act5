# Sa Poste Café Website (`WebDec-Act5`)

> **“Kaon, Inom Kag Mag-Move-On!”**  
> A responsive multi-page website built for **Sa Poste Café** (Del Carmen St., Jaro, Iloilo City) using pure **HTML5**, **CSS3**, **Vanilla JavaScript**, and the **Browser WebGL API** — with no front-end UI frameworks.

- **Live Website:** [https://sapostecafe.vercel.app](https://sapostecafe.vercel.app)
- **Repository:** [github.com/Mes-Folz/WebDec-Act5](https://github.com/Mes-Folz/WebDec-Act5)

---

## Promotional Video

A 60 fps page-by-page walkthrough of the live **Sa Poste Café** website ([`sa-poste-promo.mp4`](sa-poste-promo.mp4)).

[![Watch the Sa Poste Café Promo Video](screenshots/Desktop-View/01-home.png)](sa-poste-promo.mp4)

- **Watch / Download MP4:** [`sa-poste-promo.mp4`](sa-poste-promo.mp4) (`1920×1080`, `60 fps`, `38.5s`)
- **Screenshots Showcase:** [`screenshots/`](screenshots/) (`Desktop-View/`, `Mobile-View/`, `JavaScript-Features/`)

---

## Business Profile

- **Business:** Sa Poste Café — Del Carmen St., Jaro, Iloilo City *(with branches across Molo, Pavia, SM Central Market, Festive KTOWN, and C1 Road)*
- **Facebook:** [facebook.com/SaPostengapangabuhi](https://www.facebook.com/SaPostengapangabuhi/)
- **Google Listing:** [share.google/C6ReE60ARxOFQWejm](https://share.google/C6ReE60ARxOFQWejm)
- **Phone:** `0930 407 7838`

---

## Pages

| Page | File | Description |
| --- | --- | --- |
| **Home** | [`index.html`](index.html) | Hero showcase, signature hot picks, café highlights, and shared navigation/footer. |
| **About Us** | [`about.html`](about.html) | Café origin story, neighborhood identity, and brand background in Iloilo City. |
| **Products** | [`products.html`](products.html) | Organized menu across Coffee & Sweet Potions, Shakes & Iced Yogurt, and Snacks with direct `?product=` routing to the Order page. |
| **Order Atelier** | [`order.html`](order.html) | Interactive drink customizer featuring a **WebGL 3D iced coffee cup**, animated pouring & falling ice cubes, real-time order bag totals, and mobile sticky preview controls. |
| **Gallery** | [`gallery.html`](gallery.html) | Photo grid showcasing the storefront, interior, drinks, desserts, counter, and shared meals. |
| **Contact** | [`contact.html`](contact.html) | Branch details, location info, and an accessible Vanilla JS-validated customer inquiry form (demonstration mode). |

---

## Key Features

- **Pure Vanilla Tech Stack:** Semantic HTML5, modular CSS3 (`CSS/`), and Vanilla JavaScript (`js/`) with zero front-end frameworks.
- **Interactive WebGL 3D Drink Customizer:** Custom `WebGL` scene (`js/coffee-webgl.js` & `js/order.js`) with live cup updates, CSS fallback, and `prefers-reduced-motion` support.
- **Shared Navigation & Mobile Drawer:** Consistent header and footer across all 6 pages with keyboard focus states, `aria-expanded` state management, and `Escape`-to-close support.
- **Persistent Light & Dark Theme:** Instant theme toggle across all pages with preference saved in `localStorage`.
- **Accessible Client-Side Form Validation:** Vanilla JS validation (`js/contact.js`) for required fields, age, email, Philippine mobile format, and inquiry messages with inline accessible feedback.

---

## Design System

- **Palette:**
  - Cream (`#FAF4EA` / `#FAF3E5`) · Warm Tan (`#EDE0C8`)
  - Espresso Coffee (`#3B2A1E` / `#241813`) · Sa Poste Crimson (`#9D160F`)
  - Terracotta (`#B5552E`) · Forest Sage (`#6E7C55` / `#526540`)
- **Typography:** `Fraunces` (display/headings) & `Work Sans` / `Inter` (body text)

---

## Project Structure

```text
WebDec-Act5/
├── index.html
├── about.html
├── products.html
├── order.html
├── gallery.html
├── contact.html
├── CSS/                  # Page & shared navigation stylesheets
├── js/                   # Shared script, WebGL 3D cup, order, & contact validation
├── Images/               # Café photography, product shots, & logo assets
├── screenshots/          # Desktop, Mobile, & JS feature screenshot compilation
├── sa-poste-promo.mp4    # 60 fps promotional walkthrough video
├── tests/                # WebGL scene verification script (coffee-scene-check.cjs)
└── docs/                 # Team task & ownership documentation
```

---

## Running Locally

Serve the root directory with any static HTTP server:

```bash
npx serve .
# or
python -m http.server 8080
```

Run the WebGL scene check:

```bash
node tests/coffee-scene-check.cjs
```

---

## Project Team (BSCS-2B)

- **Camariosa (Ace)** — Home page, shared navigation, mobile menu drawer, and light/dark theme toggle
- **Cadungan (Kurt)** — About Us page, Gallery page, and business research
- **Cartagena (Fritz)** — Products & menu layout, categories, and item organization
- **Austria (Francis)** — Interactive Order Atelier, WebGL 3D coffee customizer, and Vercel deployment
- **Garmino (Mesiah)** — Contact page validation, project documentation, and presentation coordination
