# Skill: Generate New Course Section

## Trigger
When asked to create or add a new section, lesson, or topic to the AI-First Development Course website.

## Context
The course uses a consistent design pattern for all sections. All sections must integrate seamlessly into the existing `index.html`.

## Steps

### 1. Update index.html
Create the new section block. Ensure it uses the following semantic structure:
```html
  <!-- ==================== NEW SECTION ==================== -->
  <section class="section [add section--dark if needed to alternate backgrounds]" id="lower-case-id">
    <div class="section-container">
      <div class="section-header">
        <span class="section-number">XX</span> <!-- Calculate next number -->
        <h2 class="section-title">New Section Title</h2>
        <p class="section-desc">Short description of this module</p>
      </div>

      <!-- Use content-grid--2col or other existing layouts -->
      <div class="content-grid content-grid--2col">
        <div class="content-card reveal-up">
           <!-- content here -->
        </div>
      </div>
    </div>
  </section>
```

### 2. Update the Navigation
Add a new link to the top navigation `ul.nav-links`:
```html
<li><a href="#lower-case-id" class="nav-link">Section Short Name</a></li>
```

### 3. Update the Footer
If it's a major section, add it to the footer "Quick Nav":
```html
<a href="#lower-case-id" id="link-footer-xxx">Section Short Name</a>
```

### 4. Styles and Logic
- Do NOT write new CSS unless a completely novel layout is required. Reuse `content-card`, `callout`, `code-block`, and `reveal-up`.
- Ensure the `id` of the section exactly matches the `href` in the navigation links so that `script.js` scroll spy works automatically.

## Rules
- Always use `reveal-up` class on internal cards for the entrance animation.
- If using code examples, wrap them in `<div class="code-block">` and assign unique IDs to `<code>` blocks so the copy button works. Add `<button class="code-copy"...>` in the header.
