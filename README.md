# Profile Card

A responsive personal profile card built as a single `index.html` file (HTML, CSS and JavaScript included). Built with OpenAI Codex as part of the AveFold Software Engineer practical assignment.

**Live site:** https://adityatakle.github.io/Profile-Card/

## Features

- **Profile header** with name, professional role and a short tagline
- **Light/dark mode toggle** that switches the whole card between themes
- **Technical skills** shown as chips with logos (Python, SQL, AWS)
- **Proof of Work** section with detail views for each project (MyPrints and Terra), including the skills used, a summary and links, plus a "Back to profile" button
- **Contact section** with Email, Resume, LinkedIn and GitHub links
- **Responsive layout** that works on desktop and mobile screens

## Projects shown on the card

| Project | Stack | Summary |
| --- | --- | --- |
| MyPrints | Python, Django, MySQL, HTML5, CSS3, JavaScript, REST APIs, Razorpay, win32print | Cloud-to-hardware Document-as-a-Service platform that automates campus printing |
| Terra | Python, Flask, SQLite, HTML5, CSS3, JavaScript, AngelOne API, CoinGecko API | Paper trading platform for Indian stocks, NASDAQ and crypto using virtual money |

## Project structure

```
Profile-Card/
├── index.html      # Page markup, styles and scripts
├── work/logos/     # Skill and project logos
└── README.md
```

## How to run locally

1. Clone the repository:
   ```
   git clone https://github.com/adityatakle/Profile-Card.git
   ```
2. Open the folder and double-click `index.html`, or open it in any browser.

No build step, server or dependencies are needed.

## Deployment

The site is hosted with GitHub Pages, deploying from the `main` branch (root folder).

## Testing

Checked manually on:

- Dark and light mode, using the toggle
- Profile view and both project detail views
- Desktop and narrow mobile widths
- Contact links (Email, Resume, LinkedIn, GitHub)

## Built with

- HTML5, CSS3 and vanilla JavaScript
- OpenAI Codex for code generation, improvements and troubleshooting

## Author

**Aditya Takle**, Software Developer
GitHub: [adityatakle](https://github.com/adityatakle)
