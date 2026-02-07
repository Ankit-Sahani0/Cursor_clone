# Cursor Website Clone

A pixel-perfect clone of the [Cursor](https://cursor.com) website homepage built with pure HTML and CSS.

## Sections Recreated

| Section | Description |
|---------|-------------|
| **Navbar** | Fixed navigation bar with logo, nav links, and buttons |
| **Hero** | Main headline, download button, and hero image |
| **Social Proof** | "Trusted by" text with 8 company logo cards |
| **Features** | 3 feature showcase images |
| **Testimonials** | 6 testimonial cards in a 3-column grid |
| **Frontier** | "Stay on the frontier" section with 3 feature cards |
| **Changelog** | 4 changelog entries in a grid layout |
| **Team** | Team section with heading, CTA button, and team photo |
| **Blog** | "Recent highlights" with 3 blog post cards |
| **CTA** | Final call-to-action with "Try Cursor now" |
| **Footer** | 5-column footer links, copyright, theme toggles, language selector |

## Fonts Used

| Font | Usage |
|------|-------|
| **CursorGothic** | Primary font (custom font loaded via `@font-face`) |
| **serif** | Fallback font |

## Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| Background (Dark) | `#14120B` | Main page background |
| Card Background | `#1B1913` | Cards, sections, footer |
| Blog Card BG | `#26241E` | Blog post cards |
| Text (Light) | `#EDECEC` | Primary text color |
| Accent (Orange) | `#F54E00` | Links, CTAs |
| Border | `#2A2A2A` | Subtle borders |

## CSS Variables

```css
:root {
    --text-color: #EDECEC;
    --bg-color: #14120B;
    --button-padding-sm: .28em .75em;
}
```

## Project Structure

```
Cursor_clone/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── README.md           # This file
├── assets/
│   └── images/         # All images and logos
│       ├── stripe-logo.svg
│       ├── openai-logo.svg
│       ├── feature-1.png
│       ├── feature-2.png
│       ├── feature-3.png
│       ├── diana-hu-avatar.webp
│       ├── shadcn-avatar.webp
│       ├── ... (other avatars)
│       ├── frontier-1.png
│       ├── frontier-2.png
│       ├── frontier-3.png
│       └── team-img.png
└── fonts/
    └── CursorGothic-Regular.woff2
```

## Screenshots

### Hero Section
![Hero Section](screenshots/cursor_ss.png)

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Flexbox, Grid, Custom Properties
- No JavaScript required for layout

## Key CSS Techniques Used

- CSS Grid for logo garden, testimonials, changelog, and footer
- Flexbox for navbar, cards, and alignment
- CSS Custom Properties (variables) for consistent theming
- Fixed positioning for sticky navbar
- `backdrop-filter` for blur effect on navbar
- Responsive units and `max-width` for layout control

## How to Run

1. Clone the repository
2. Open `index.html` in your browser
3. No build process required!

## Author

Built as part of Web Dev Cohort Assignment-1

## License

This project is for educational purposes only. All design rights belong to [Cursor](https://cursor.com).
