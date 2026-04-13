# AI-First Development Mini-Course

A single-page educational website for Frontend Engineers to learn about AI-First Development principles, including `AGENTS.md`, `.cursor/rules`, and AI Skills.

## Tech Stack
- Frontend: Vanilla HTML5, CSS3, JavaScript (ES6+)
- No frameworks or build tools are used.
- Styling: Custom vanilla CSS with CSS Variables, Dark Theme, Glassmorphism.
- Animations: CSS animations and lightweight vanilla JS Intersection Observer.

## Environment & Commands
- **Local Dev**: Simply open `index.html` in a web browser using Live Server or a simple HTTP server (e.g., `npx serve .` or Python's `http.server`).
- **Assets**: Images are located in the `assets/` directory.

## Project Structure
```text
/
├── index.html       # Main HTML structure and content
├── styles.css       # Core styling, variables, layout, and animations
├── script.js        # Logic for navbar, smooth scroll, animations, particles
├── assets/          # Contains generated images for the course
├── AGENTS.md        # This file (Context entry point)
├── .cursor/
│   └── rules/       # Global AI coding rules
└── .gemini/
    └── skills/      # Resuable AI commands/skills for this project
```

## Boundaries

### Always
- Keep HTML semantic and accessible (use proper tags, aria hints).
- Maintain the aesthetic: use existing CSS variables (e.g., `var(--accent-cyan)`, `var(--bg-card)`) rather than hardcoding new hex colors.
- Follow a modular approach in `script.js` by wrapping logic in functions like `initNavbar()`.
- Use `requestAnimationFrame` for scroll events to ensure 60fps performance.

### Ask First
- Before adding external dependencies or libraries (e.g., Tailwind, jQuery, GSAP). The goal is to keep it vanilla!
- Before making significant changes to the established color palette or design language.

### Never
- Introduce inline CSS styles unless absolutely necessary for dynamic layout calculations.
- Use `var` in JavaScript (strictly `const` and `let`).
- Overwrite existing `index.html` structure without ensuring the responsive navigation remains intact.
