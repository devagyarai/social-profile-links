# Social Links Profile

A responsive personal social links profile built with semantic HTML5 and modern CSS3, based on the [Frontend Mentor Social Links Profile](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ) challenge.

![Social Links Profile preview](./preview.png)

## Features

- Minimal dark profile card with lime-green accent styling
- Responsive layout across mobile, tablet, and desktop viewports (`320px` to `1440px+`)
- Locally hosted Inter static font weights (`400`, `600`, `700`) with `font-display: swap`
- Optimised WebP developer emblem avatar (`352×352px`, circular crop)
- Interactive hover, active, and keyboard focus states with zero JavaScript required

## Technologies Used

- **HTML5** — semantic document structure and metadata
- **CSS3** — custom properties, Flexbox, CSS Grid, and responsive media queries
- **Inter** — self-hosted static font files licensed under the SIL Open Font License (`assets/fonts/OFL.txt`)

## Accessibility

- Semantic landmarks (`main`, `article`, `header`, `nav`, `footer`) and proper heading hierarchy
- High-contrast text and interactive states on both default and hovered/focused buttons
- Visible keyboard focus indicators using `:focus-visible`
- Respects `prefers-reduced-motion`
- Descriptive image `alt` text and secure external link attributes (`target="_blank" rel="noopener noreferrer"`)

## Project Structure

```text
social-profile-links/
├── assets/
│   ├── fonts/
│   │   ├── OFL.txt
│   │   └── static/
│   │       ├── Inter-Bold.ttf
│   │       ├── Inter-Regular.ttf
│   │       └── Inter-SemiBold.ttf
│   └── images/
│       ├── avatar-devagya.webp
│       └── favicon-32x32.png
├── .gitignore
├── index.html
├── preview.png
├── README.md
└── styles.css
```

## Run Locally

Clone the repository and serve it with any static HTTP server:

```bash
git clone https://github.com/devagyarai/social-profile-links.git
cd social-profile-links
python -m http.server 4173 --bind 127.0.0.1
```

Then open `http://127.0.0.1:4173/` in your browser.

*(Live demo: not yet deployed.)*

## Acknowledgments

Design challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).

## Author

**Devagya Rai Sharma**

- GitHub: [github.com/devagyarai](https://github.com/devagyarai)
- LinkedIn: [linkedin.com/in/devagya-rai-119616355](https://linkedin.com/in/devagya-rai-119616355)
