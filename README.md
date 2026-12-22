# Diagnostic Workshops for Businesses — Landing Page

A responsive, single-page Polish-language landing page (**"Warsztaty diagnostyczne dla firm — Ewelina Chudy"**) created as a university project. Designed around a clear B2B conversion flow — diagnosing the root cause of declining sales before investing in marketing campaigns — built entirely in vanilla web technologies with zero frameworks or build step.

**Live Demo:** [wwwarsztatyew.netlify.app](https://wwwarsztatyew.netlify.app/)

---

## Features

- **Interactive Pricing Calculator** — calculates an estimated workshop cost and price range in real time based on workshop type (Sales Diagnostics, Brand & Social Media, Processes & Customer Service), number of days (1–5), hours per day (2–8), and group size (4–30 people). Passes the quote directly into the booking form.
- **Dynamic Topic Explorer** — lets visitors select one of 6 common business problems (declining sales, customer churn, lack of new clients, low brand visibility, outgrown processes, partnerships) to read a tailored diagnostic guide and pre-fill their consultation topic.
- **Consultation Slot Picker & Booking Form** — dynamically generates the next 10 business days with selectable time slots, form validation, and a `mailto:` booking summary combining contact info, chosen slot, and calculator estimate.
- **Accessible Case Study Modal & FAQ** — full case study dialog with keyboard navigation (`Enter`/`Space` to open, `Escape` or backdrop click to close, scroll lock) alongside a native `<details>`/`<summary>` FAQ accordion.
- **Custom Visuals & Motion** — animated inline SVG sales-trend chart in the hero section, staggered scroll-reveal transitions via `IntersectionObserver`, and full support for `prefers-reduced-motion`.

## Page Structure

1. **Sticky Navigation** — anchor links to key sections and a primary booking CTA
2. **Hero** — value proposition, starting price badge, CTA, and animated SVG diagnostic card
3. **Problem & Method** — key pain points, workshop overview, and quick-facts panel
4. **5-Step Process** — visual step-by-step workflow from discovery call to final report
5. **Offer & Price Calculator** — 3 workshop tracks linked directly to the live cost estimator
6. **Results & Case Studies** — measurable outcomes and interactive modal case study
7. **Knowledge Base & FAQ** — interactive problem picker and common objections
8. **Expert Profile & Booking** — bio, social links, calendar slot selector, and contact form

## Tech Stack

- **HTML5** — semantic sections, accessible ARIA attributes, native `<details>` accordion
- **CSS3** — custom properties, responsive Grid/Flexbox layouts, fluid `clamp()` typography, keyframe animations
- **Vanilla JavaScript (ES6+)** — pricing logic, dynamic topic rendering, business-day slot generator, modal handling, `IntersectionObserver` scroll reveals
- **Typography** — Google Fonts (`Montserrat` & `Inter`)
- **Hosting** — deployed on [Netlify](https://wwwarsztatyew.netlify.app/), ready for GitHub Pages with no build step

## Repository Structure

```text
diagnosis-workshops/
├── index.html      # Complete single-file landing page (markup, styles, scripts)
├── .gitignore
└── README.md
```

## Run Locally

```bash
git clone https://github.com/pastheclipse/diagnosis-workshops.git
cd diagnosis-workshops
```

Open `index.html` directly in any modern browser (or serve it with a local static server such as VS Code Live Server).

> **Note:** Contact e-mail, sample availability slots, and example rates in the calculator are placeholder values intended for demonstration.