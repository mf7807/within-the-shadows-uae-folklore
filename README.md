# 🌑 Within the Shadows - UAE Folklore & Legends

A culturally immersive, multi-page responsive website exploring traditional Emirati mythology, jinn stories, and urban folklore. Built with semantic HTML, CSS Flexbox & Grid, and interactive media to bring desert legends to life in a modern digital format.


## About the Project

The UAE has a rich oral storytelling tradition — tales of jinn, haunted places, and supernatural happenings passed down through generations. **Within the Shadow** preserves and presents these stories in an engaging, accessible digital format.

The "shadow" theme evokes the mystique of half-seen beings, desert lights, and ancient spirits, creating an atmospheric and emotionally resonant user experience.


## 📸 Screenshots

| Desktop | Tablet | Mobile |
|---------|--------|--------|
| <img width="600" alt="Desktop" src="https://github.com/user-attachments/assets/c34b5cc0-7792-4427-8afb-90df4c3abc1e" /> | <img width="300" alt="Tablet" src="https://github.com/user-attachments/assets/f7127931-91a9-443d-8327-a9bae216dd46" /> | <img width="300"  alt="Mobile" src="https://github.com/user-attachments/assets/b98645e6-3201-4227-ba15-921a21764846" /> |


## Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Introduction to the folklore theme |
| Haunted Places | `page2.html` | Folklore story page using **Flexbox** layout |
| Legends & Myths | `page3.html` | Folklore story page using **CSS Grid** layout |
| Contact / Share Your Story | `page4.html` | User submission form |
| References | `references.html` | Cited sources and further reading |



## Features

- **Semantic HTML5** — `<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>` used throughout
- **Responsive Design** — Mobile-first approach with breakpoints at 768px (tablet) and 1024px (desktop)
- **CSS Variables & Transitions** — Consistent theming and smooth hover/focus animations
- **Media Integration** — Embedded `<audio>` and `<video>` with accessible controls and fallback text
- **Contact Form** — Includes text, email, tel, date, textarea inputs with proper labels
- **Accessibility** — Alt text on all images, visible focus states, keyboard-navigable media controls
- **Performance Optimization** — Compressed images (JPEG/AVIF), `srcset`/`<picture>` for responsive images, `preload="metadata"` for media



## Project Structure

```
within-the-shadow-uae-folklore/
├── index.html
├── page2.html
├── page3.html
├── page4.html
├── references.html
├── assets/
│   ├── css/
│   │   └── style.css
│   └── media/
└── README.md
```

## CSS & Layout Strategy

All styles are in `assets/css/style.css`.

**Layout:**
- **Flexbox** for story card rows — ideal for wrapping and reordering content on smaller screens
- **CSS Grid** for complex multi-column, magazine-style pages with mixed content types

**Responsive Breakpoints:**
- Mobile: default (up to 767px)
- Tablet: `@media (min-width: 768px)` — two-column layouts
- Desktop: `@media (min-width: 1024px)` — multi-column/grid layouts

**Interactivity:**
- CSS transitions on button hovers
- Fade-in animations on page load / card hover
- Pseudo-classes: `:hover`, `:focus`, `:active`



## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Custom Properties, Animations)
- JavaScript (Hamburger menu toggle, focus management)



## Accessibility

- All images have descriptive `alt` text
- All form inputs have associated `<label>` elements
- Focus states are visible and meet accessibility standards
- Media elements use native `controls` for keyboard accessibility



## 📚 References

All external sources, folklore references, and media credits are documented in [`references.html`](references.html).


