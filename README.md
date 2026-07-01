# Kavin Kumar E — Developer Portfolio

A modern, animated, fully responsive personal portfolio website for **Kavin Kumar E**, a Java Full Stack Developer. Built with pure **HTML5, CSS3, and vanilla JavaScript** — no frameworks, no build step, just open and go.

🔗 **Live Preview:** Open `index.html` in any browser, or deploy the folder as-is to any static host (GitHub Pages, Netlify, Vercel).

---

## ✨ Features

### Core Animations
- **Fade In** — hero content fades in smoothly on load
- **Slide Up** — staggered slide-up entrance for hero text elements
- **Zoom In** — hero profile image zooms into place
- **Floating Elements** — ambient tech icons floating in the hero background
- **Glowing Buttons** — primary CTAs glow softly on hover
- **Smooth Hover Effects** — consistent hover states across cards, links, and buttons
- **Smooth Scroll** — anchor navigation scrolls smoothly with navbar offset
- **Card Tilt Effect** — 3D tilt on project cards, stat cards, and timeline cards, following the cursor
- **Animated Gradient Background** — fixed, slowly drifting violet/cyan gradient blobs with a subtle grid overlay
- **Loading Animation** — branded preloader screen shown while assets load

### Extra Features
- **Scroll Progress Bar** — thin gradient bar at the top tracking scroll position
- **Dark Theme** — deep near-black background with violet/cyan accent palette
- **Animated Cursor** — custom dot + trailing ring cursor that reacts to interactive elements (desktop only)
- **Typing Effect** — hero subtitle cycles through role titles with a typewriter animation
- **Responsive Design** — fully adaptive layout for desktop, tablet, and mobile
- **SEO Meta Tags** — title, description, keywords, Open Graph, and Twitter Card tags
- **Custom Favicon** — SVG monogram favicon matching the brand palette
- **Preloader** — animated `<KAVIN/>` loading screen
- **Scroll Reveal Animation** — sections and cards fade/slide into view as you scroll (Intersection Observer)
- **Active Navbar** — nav link highlights automatically based on the section in view
- **Sticky Navigation** — navbar stays fixed and gains a blurred background on scroll
- **Back to Top Button** — appears after scrolling, smoothly returns to the hero
- **Clean Folder Structure** — organized, predictable file layout (see below)
- **Well Commented Code** — every file is commented by section for easy customization

---

## 📁 Folder Structure

```
portfolio/
│── index.html              # Main HTML file (all sections)
│── css/
│     └── style.css         # All styling, animations, responsive rules
│── js/
│     └── script.js         # All interactivity and animation logic
│── images/
│     ├── profile.png              # Hero profile photo
│     ├── project-dashboard.jpeg   # Smart Student Dashboard screenshot
│     ├── project-wallet.jpeg      # Digital Wallet System screenshot
│     └── project-quiz-3.png       # Quiz App screenshot (welcome screen)
│── assets/
│     └── favicon.svg       # Custom SVG favicon (KK monogram)
│── resume/
│     └── Kavin_Kumar_Resume.pdf   # Downloadable resume
│── README.md                # This file
```

---

## 🧩 Sections

1. **Hero** — Name, animated role typing effect, intro, CTAs, social links, profile photo with floating tech badges
2. **About** — Bio, key info (education, location, role, email), animated stat counters, resume download
3. **Skills** — Grouped skill cards: Frontend, Backend, Database, Tools
4. **Projects** — 3 featured projects with screenshots, descriptions, tech tags, and GitHub links:
   - Smart Student Dashboard
   - Digital Wallet System
   - Quiz Application
5. **Experience** — Timeline of internship, certification, and education
6. **Contact** — Contact info cards + a client-side contact form
7. **Footer** — Logo, credit line, social icons

---

## 🎨 Design System

| Token | Value |
|---|---|
| Background | `#08070d` (near-black) |
| Card surface | `#14121f` |
| Accent — Violet | `#8b5cf6` |
| Accent — Cyan | `#22d3ee` |
| Display font | `Sora` |
| Body font | `Inter` |
| Mono/label font | `JetBrains Mono` |

---

## ⚙️ Customization Guide

- **Colors:** edit the CSS variables at the top of `css/style.css` under `:root`.
- **Content:** edit text directly inside `index.html` — each section is clearly commented.
- **Typing effect roles:** edit the `roles` array in `js/script.js`.
- **Projects:** duplicate a `.project-card` block in the Projects section and update the image, text, tags, and links.
- **Contact form:** the form currently confirms submission client-side only. To make it functional, connect the `<form>` in `index.html` to a service like [Formspree](https://formspree.io) or your own backend endpoint, and update the `submit` handler in `js/script.js` accordingly.

---

## 🚀 Deployment

Since this is a static site with no build step, you can deploy it directly:

- **GitHub Pages:** push the `portfolio/` folder contents to a repo and enable Pages on the `main` branch.
- **Netlify / Vercel:** drag-and-drop the folder or connect the repo — no build command needed.

---

## 📬 Contact

- **Email:** kavin30684@gmail.com
- **Phone:** +91 6380887749
- **LinkedIn:** [linkedin.com/in/kavin-kumar-b39b49295](https://www.linkedin.com/in/kavin-kumar-b39b49295)
- **GitHub:** [github.com/KavinKumar-dev](https://github.com/KavinKumar-dev)

---

Designed & built with ❤️ for Kavin Kumar E.
