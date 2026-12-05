# Network Security — Cyber Security Awareness Website

**My first website project.** A multi-page website that teaches online safety in a simple way: security tips, articles, a strong password generator and two mini games. It is written in plain HTML, CSS and JavaScript, with no frameworks or libraries, and deployed automatically to GitHub Pages.

### 🔗 [Live demo](https://epoch2030.github.io/Network-security/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)

## What's inside

| Page | What it does |
| --- | --- |
| **Home** (`index.html`) | About section, a short video, and five tip buttons (passwords, email, internet, devices, cyber attacks). Each click shows a random tip. |
| **Articles** (`articles.html`) | Six beginner-friendly articles: cloud security, public Wi-Fi, common hacking methods, data protection, firewalls and IoT security. |
| **Tools** (`password.html`) | A strong password generator (details below). |
| **Play** (`play.html`) | Entry page for the two mini games. |
| **Contact** (`contact.html`) | An article request form (name, email, note). |

### Strong password generator

- Length slider and character set options: lowercase, uppercase, numbers, symbols
- Option to avoid look-alike characters (`O`, `0`, `l`, `1`)
- Uses the browser's cryptographically secure random generator (`crypto.getRandomValues`)
- Optional seed for reproducible passwords
- Live **entropy** score in bits, a strength meter (Very weak → Very strong) and an estimated crack time
- Show/hide, copy to clipboard and download as `.txt`

### Mini games

- **Password Builder** (`game1/`): make four choices (letter case, length, character variety, extra rules) and get a score with a result screen: weak, could be better, or strong.
- **Cyber True/False Quiz** (`game2/`): five picture-based true/false questions with instant feedback and a final score.

## Tech stack

- **HTML5** for page structure
- **CSS3** for the dark green "cyber" theme, grid background, glow effects, fixed navigation bar and responsive layout
- **Vanilla JavaScript** for the tip generator, password generator and both games
- **GitHub Actions + GitHub Pages** for automatic deployment on every push to `main` (`.github/workflows/static.yml`)

## Run locally

No build step or installation is needed.

```bash
git clone https://github.com/Epoch2030/Network-security.git
cd Network-security
open index.html        # macOS. On Windows: start index.html
```

Or serve it locally, for example with `python3 -m http.server`, and visit `http://localhost:8000`.

## Project structure

```
Network-security/
├── index.html          # Home page: about, video, tip buttons
├── articles.html       # Security articles
├── password.html       # Strong password generator
├── play.html           # Games menu
├── contact.html        # Article request form
├── Styles.css          # Shared styles
├── game1/              # Password Builder game (HTML, CSS, JS, images)
├── game2/              # True/False quiz (HTML, CSS, JS, images)
├── images/             # Site images
├── videos/             # Home page video
└── .github/workflows/  # GitHub Pages deployment
```

The `Burak_Cemre_Mehmet_Esma_Project 2/` folder keeps the original version of the project as it was submitted.

## What I learned

This was my first website, and it taught me the basics of web development:

- Building a multi-page site with shared navigation and styles
- Handling DOM events and updating the page with JavaScript
- Generating secure random values in the browser and estimating password strength with entropy
- Building simple step-based game logic and score systems
- Publishing a site with GitHub Pages and GitHub Actions

## Notes

- Built as a four-person team project.
- GitHub Pages only serves static files, so the contact form does not send messages on the live site.
