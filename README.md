# Ida-Sofie Karlsson – CV Website

A clean, responsive CV website built with plain HTML and CSS. This is my individual frontend project, *Project 1 – Modern CV Web Page*.

**Live website:** [https://idasofiekarlsson.github.io/CV-IT/]

## About the project

The site presents my CV as a single page: a header with my name and a short tagline, followed by a summary, contact links, work experience, education, languages and skills. The goal was to keep it simple, professional and easy to read on both desktop and mobile.

## Sections

- Header with name, tagline and photo
- Summary
- Contact (email, LinkedIn, GitHub)
- Work experience
- Education
- Languages
- Skills

## Built with

- **HTML5** with semantic elements (`header`, `main`, `section`, `article`, `footer`)
- **CSS3** in an external stylesheet
  - CSS Grid for the main page layout
  - Flexbox for the header, lists, language rows and skill chips
  - CSS custom properties for colours, fonts and line widths
  - Media queries for responsiveness
- **Google Fonts:** Agrave Pro (tagline), Fira Sans (headings), Montserrat (body text)
- **normalize.css** for consistent default styling across browsers

## Design

| Role | Name | Hex |
|---|---|---|
| Headings and body text | Deep slate | `#1F3A4D` |
| Secondary text and divider lines | Dusty blue | `#4F6F80` |
| Header, footer and skill chips | Mist | `#D3DEE4` |
| Links and small details | Burnt copper | `#A8561A` |

The palette is meant to feel calm, trustworthy and professional. The copper accent is used sparingly for links, the tagline and the small line under each heading.

## Responsive design

The CSS is written mobile first. On small screens everything is stacked in one column with the photo on top. From 800 px and wider, the page switches to a two-column grid with a narrow left column and a wider main column. I checked the layout at desktop, tablet and phone widths.

## Project structure

```
.
├── index.html
├── styles/
│   └── styles.css
├── images/
│   └── Bild2.png
└── README.md
```

## Running locally

1. Clone the repository
2. Open `index.html` in a browser

No build step or dependencies are needed.

## Notes

- Contact details are limited to my email, LinkedIn and GitHub. No home address or phone number is published.
- The site is deployed with GitHub Pages.
