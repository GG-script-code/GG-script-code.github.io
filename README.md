# Giuseppe Gerardi — Professional Portfolio

A personal portfolio showcasing professional experience and selected case studies across quantitative risk management, regulatory data governance, data engineering, and applied AI.

**Live website:** [https://gg-script-code.github.io/](https://gg-script-code.github.io/)

## Overview

This repository contains the source code for my personal portfolio website.

The website presents my professional background, areas of expertise, selected projects, curriculum vitae, and contact information.

It is implemented as a responsive static website using semantic HTML5, Sass, and CSS3, without JavaScript dependencies.

## Website

The portfolio is organized into five pages:

| Page                                                           | Description                                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Home](https://gg-script-code.github.io/)                      | Professional introduction, areas of expertise, and featured case studies |
| [About](https://gg-script-code.github.io/about.html)           | Professional background, experience, and working approach                |
| [Case Studies](https://gg-script-code.github.io/projects.html) | Detailed descriptions of selected projects                               |
| [CV](https://gg-script-code.github.io/cv.html)                 | HTML curriculum vitae and downloadable PDF                               |
| [Contact](https://gg-script-code.github.io/contact.html)       | Contact form and professional links                                      |

## Featured Case Studies

The portfolio presents four selected case studies:

- **RiskFlow-Engine** — Regulatory reporting automation, quantitative risk workflows, and data governance.
- **Agentic-DocExtract** — Applied language models and retrieval techniques for document and reporting workflows.
- **EpiData-Shield** — Epidemiological data processing and time-dependent SIRD modelling.
- **Finnova to Prometeia Pipeline** — Data integration, lineage, validation, and reconciliation.

Explore the [complete case studies](https://gg-script-code.github.io/projects.html).

## Technology Stack

The project uses:

- **HTML5** — Semantic document structure and forms.
- **CSS3** — Styling and responsive presentation.
- **Sass/SCSS** — Modular stylesheets and maintainable design rules.
- **Bootstrap 5.3.2 CSS** — Selected layout and utility classes, loaded via CDN.
- **Flexbox and CSS Grid** — Responsive layout systems.
- **Google Fonts** — Inter and Poppins typography.
- **Git and GitHub** — Version control and source code hosting.
- **GitHub Pages** — Static website hosting.

The website does not use JavaScript. Responsive navigation relies on native HTML elements and CSS.

## Project Structure

```
.
├── index.html
├── about.html
├── projects.html
├── cv.html
├── contact.html
├── CV_Giuseppe_Gerardi.pdf
└── assets/
    ├── css/
    │   ├── style.scss
    │   ├── style.css
    │   ├── _index.scss
    │   ├── _variables.scss
    │   ├── _mixins.scss
    │   ├── _base.scss
    │   ├── _header.scss
    │   ├── _footer.scss
    │   └── _sections.scss
    ├── favicon/
    └── img/
```

`style.scss` is the Sass entry point. It imports the modular Sass architecture through `_index.scss`.

The compiled `style.css` file is the stylesheet referenced by the HTML pages.

## Getting Started

### Prerequisites

- A modern web browser.
- Git.
- Dart Sass, if you intend to modify and recompile the stylesheets.

### Clone the repository

```
git clone https://github.com/GG-script-code/GG-script-code.github.io.git
cd GG-script-code.github.io
```

### Run locally

Open `index.html` in a browser, or use a local static HTTP server from the repository root.

### Compile Sass

After installing Dart Sass, regenerate the compiled stylesheet with:

```
sass --no-source-map assets/css/style.scss assets/css/style.css
```

The generated CSS file is used by all website pages.

## Contact Form

The contact page contains an HTML form configured to submit messages through Formspree using HTTP POST.

The form includes name, email, subject, and message fields.

Successful message delivery depends on the external Formspree service and its configuration.

## Deployment

The website is hosted through GitHub Pages.

The `main` branch is the canonical source for the published portfolio.

**Live website:** [https://gg-script-code.github.io/](https://gg-script-code.github.io/)

## Contact

- **Portfolio:** [gg-script-code.github.io](https://gg-script-code.github.io/)
- **LinkedIn:** [linkedin.com/in/giuseppegerardi](https://linkedin.com/in/giuseppegerardi)
- **GitHub:** [github.com/GG-script-code](https://github.com/GG-script-code)
