# Luthier & Co. 🎻

**The Art of Crafting Exceptional Sound.**

Luthier & Co. is a conceptual website developed as part of a Web Design academic project. It presents a premium musical instrument brand focused on traditional craftsmanship, acoustic excellence and the art of lutherie.

The website showcases the brand, its story, its team of luthiers and a collection of handcrafted musical instruments through an elegant, modern interface.

---

## Overview

The project focuses on creating a premium digital experience with a sophisticated visual identity, combining a dark interface, amber and gold accents, refined typography and subtle interactive effects.

### Main Features

- Multi-page website with consistent navigation.
- Responsive layouts for different screen sizes.
- Premium dark-themed visual identity.
- Instrument collection presented through an image-based catalog.
- Dedicated brand and team presentation pages.
- Contact and custom quotation request interface.
- Hover effects, transitions and interactive visual elements.
- Custom CSS styling combined with Tailwind CSS utilities.

---

## Pages

| Page | Description |
|---|---|
| **Home** | Brand introduction with a full-screen hero section and access to the instrument collection. |
| **About** | Presents the story, philosophy and craftsmanship behind Luthier & Co. |
| **Masters** | Introduces the luthiers, their specialties and professional experience. |
| **Collections** | Displays a catalog of 12 musical instruments. |
| **Contact** | Provides a custom quotation request form and workshop information. |

### Instrument Collection

The catalog features 12 different instruments:

- Midnight Archtop — Guitar
- Legacy Violin — Violin
- Majestic Grand — Grand Piano
- Celestial Harp — Harp
- Noir Saxophone — Saxophone
- Deep Bass — Double Bass
- Silver Flute — Flute
- Solo Cello — Cello
- Ebony Woodwind — Clarinet
- Orchestra Timpani — Timpani
- Golden Trumpet — Trumpet
- Antique Lute — Lute

---

## Design & Visual Identity

The website follows a premium and minimalist design direction.

**Color palette:**
- Deep black (`#0f0f0f`) — Main background.
- Amber (`#f59e0b`) — Primary highlights.
- Dark amber (`#b45309`) — Borders and interactive elements.
- Soft gray (`#a1a1aa`) — Secondary text.
- Light gray (`#e5e7eb`) — Main typography.

**Design elements:**
- Glass-style navigation bar.
- Elegant serif typography for headings.
- Gold accent effects and subtle glow.
- Responsive grid layouts.
- Image hover transitions and scaling effects.
- Consistent visual language across pages.

---

## Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and semantic content |
| Tailwind CSS | Utility-first styling and responsive layouts |
| CSS3 | Custom styling, transitions, effects and visual identity |
| Google Fonts / System Fonts | Typography |
| Unsplash | External photography |

Tailwind CSS is included through its CDN, while custom styles are maintained in separate CSS files.

---

## Project Structure

```text
TrabalhoPWC/
│
└── Trabalho PWC/
    │
    ├── index.html
    ├── sobre.html
    ├── equipa.html
    ├── projetos.html
    ├── contacto.html
    │
    ├── style_index.css
    ├── style_sobre.css
    ├── style_equipa.css
    ├── style.css
    │
    └── imagens/
        ├── guitarra.jpg
        ├── violino.jpg
        ├── piano.jpg
        ├── harpa.jpg
        ├── saxofone.jpg
        ├── contrabaixo.jpg
        ├── flauta.jpg
        ├── violoncelo.jpg
        ├── clarinete.jpg
        ├── timbales.jpg
        ├── trompete.jpg
        └── alaude.jpg
```

---

## Getting Started

### Requirements

- A modern web browser.
- Internet connection to load Tailwind CSS and externally hosted images.

No Node.js installation, package manager or build process is required.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/Afonsosequeira04/TrabalhoPWC.git
```

Navigate to the project directory:

```bash
cd TrabalhoPWC
cd "Trabalho PWC"
```

**Option 1 — Open directly**

Open `index.html` in your browser.

**Option 2 — Run a local development server**

Using Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

---

## Project Goals

This project explores the practical application of web design and front-end development concepts, including:

- Structuring multi-page websites with HTML5.
- Applying responsive layouts with Tailwind CSS.
- Developing custom visual identities with CSS.
- Organizing website content and navigation.
- Creating reusable visual patterns and consistent page layouts.
- Improving user experience through transitions and interactive elements.

---

## Notes

Luthier & Co. is a conceptual academic project. The contact and quotation form is currently a front-end interface and does not have a connected backend or email submission service.
