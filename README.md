<div align="center">

# SAGAS OF VALOR

**Multi-page static HTML & CSS historical showcase chronicling 19 major Indian military operations and counter-terrorism crises (1947–2025).**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222222?logo=githubpages&logoColor=white)

[**Live Site (Light Mode)**](https://saksham237.github.io/SAGAS-OF-VALOR/) · [**Live Site (Dark Mode)**](https://saksham237.github.io/SAGAS-OF-VALOR/dark.html) · [GitHub](https://github.com/SAKSHAM237)

</div>

---

## Overview

**SAGAS OF VALOR** is a pure HTML5 and CSS3 historical archive built by **Saksham Sharma** (`B.Tech CSE – Data Science`, ABES Engineering College) and published on GitHub Pages. It pairs a tiered visual gallery (`index.html` and `dark.html`) with **19 standalone strategic analysis pages** featuring sticky navigation, narrative breakdowns, and structured timeline/order-of-battle data tables.

---

## Design & Structure

- **Dual Theme Views:**
  - [`index.html`](index.html) — Light mode card gallery with a high-contrast terminal-inspired project footer.
  - [`dark.html`](dark.html) — Dedicated dark mode card gallery with an IDE-style project footer and one-click mode switcher.
- **Three-Tier Significance Hierarchy:**
  - **Tier 1 (`450px`, dark crimson border):** Defining conflicts (`1947 Operation Gulmarg`, `1971 Bangladesh Liberation War`, `2008 26/11 Mumbai Attacks`, `2025 Operation Sindoor`).
  - **Tier 2 (`390px`, red border):** Major wars and high-impact national crises (`1965`, `1993`, `1999`, `2001 Parliament`, `2006`, `2019`, `2025 Pahalgam`).
  - **Tier 3 (`300px`, gold border):** Targeted terror attacks and regional security engagements (`2000–2024`).
- **Self-Contained Case-Study Pages:** Each chapter page (`1.gulmarg.html` through `19.html`) uses custom sticky top navigation, Georgia serif editorial typography, callout sections, and structured HTML data appendices with zero external JS frameworks.

---

## Chapter Index (1947–2025)

| # | Year | Chapter | File | Tier |
| :-: | :-: | --- | --- | :-: |
| 1 | 1947 | Operation Gulmarg (Invasion of J&K) | [`1.gulmarg.html`](1.gulmarg.html) | Tier 1 |
| 2 | 1965 | The 1965 War | [`2. 1965 War.html`](2.%201965%20War.html) | Tier 2 |
| 3 | 1971 | The Bangladesh Liberation War | [`3.html`](3.html) | Tier 1 |
| 4 | 1993 | Mumbai Serial Bombings | [`4.html`](4.html) | Tier 2 |
| 5 | 1999 | Kargil War | [`5.html`](5.html) | Tier 2 |
| 6 | 2000 | Red Fort Attack | [`6.html`](6.html) | Tier 3 |
| 7 | 2001 | J&K Assembly Bombing | [`7.html`](7.html) | Tier 3 |
| 8 | 2001 | Parliament Attack (Op Parakram) | [`8.html`](8.html) | Tier 2 |
| 9 | 2002 | Kaluchak Army Camp Attack | [`9.html`](9.html) | Tier 3 |
| 10 | 2002 | Akshardham Temple Attack | [`10.html`](10.html) | Tier 3 |
| 11 | 2005 | 2005 Delhi Diwali Bombings | [`11.html`](11.html) | Tier 3 |
| 12 | 2006 | 2006 Mumbai Train Bombings | [`12.html`](12.html) | Tier 2 |
| 13 | 2008 | 26/11 Mumbai Attacks | [`13.html`](13.html) | Tier 1 |
| 14 | 2016 | Pathankot Airbase Attack | [`14.html`](14.html) | Tier 3 |
| 15 | 2016 | Uri Base Attack | [`15.html`](15.html) | Tier 3 |
| 16 | 2019 | Pulwama & Balakot Crisis | [`16.html`](16.html) | Tier 2 |
| 17 | 2024 | Reasi Pilgrim Bus Attack | [`17.html`](17.html) | Tier 3 |
| 18 | 2025 | Pahalgam Tourist Massacre | [`18.html`](18.html) | Tier 2 |
| 19 | 2025 | Operation Sindoor (The 4-Day War) | [`19.html`](19.html) | Tier 1 |

---

## Running Locally

No build step or package manager is required.

```bash
git clone https://github.com/SAKSHAM237/SAGAS-OF-VALOR.git
cd SAGAS-OF-VALOR
# Open index.html directly or serve locally:
python -m http.server 8000
```

> **Note:** Navigation links inside `index.html` and `dark.html` point to the live GitHub Pages deployment at `https://saksham237.github.io/SAGAS-OF-VALOR/`.

---

## Disclaimer

This project was created as an academic HTML/CSS web development submission. Historical summaries and figures were compiled from public internet sources for educational purposes and may differ from official records.
