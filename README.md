# Skills and Brains — Video Tutorial Website

Premium HTML + CSS + JavaScript website that helps students learn how to log in and use **Morattu Coder** and **LeetCode**.

## Quick start

Open `index.html` in your browser, or serve the folder locally:

```bash
# Example (Python)
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Folder structure

```text
skillsandbrains-tutorial/
├── index.html                 # Home / landing page
├── morattu-coder.html         # Morattu Coder tutorial
├── leetcode.html              # LeetCode tutorial
├── css/
│   └── style.css              # Shared design system
├── js/
│   └── script.js              # Nav, scroll, animations
├── assets/
│   ├── logo/
│   │   ├── skillsandbrains-logo.jpg
│   │   ├── morattu-coder-logo.png
│   │   └── leetcode-logo.png
│   ├── videos/
│   │   ├── morattu-coder-tutorial.mp4
│   │   └── leetcode-tutorial.mp4
│   └── images/                # Optional posters / extras
└── README.md
```

## Replacing assets

| Asset | Path |
| --- | --- |
| Skills and Brains logo | `assets/logo/skillsandbrains-logo.jpg` |
| Morattu Coder logo | `assets/logo/morattu-coder-logo.png` |
| LeetCode logo | `assets/logo/leetcode-logo.png` |
| Morattu Coder video | `assets/videos/morattu-coder-tutorial.mp4` |
| LeetCode video | `assets/videos/leetcode-tutorial.mp4` |

Keep the same filenames, or update the `src` paths in the HTML files.

Optional video poster images:

- `assets/images/morattu-coder-poster.jpg`
- `assets/images/leetcode-poster.jpg`

Add a `poster="assets/images/..."` attribute on the `<video>` tag if you use them.

## Editing content

Important sections are marked with HTML comments, for example:

```html
<!-- =========================
     TUTORIAL VIDEO
========================= -->
```

### Tutorial steps

On `morattu-coder.html` and `leetcode.html`, each step is a single `<li class="instruction-card">` block. Change the title and paragraph text inside those blocks.

### Contact email

Update the mailto link in the Contact section of `index.html`.

### Brand colors

CSS variables live at the top of `css/style.css`:

```css
:root {
  --primary: #8b1e2d; /* from Skills and Brains logo */
  ...
}
```

## Features

- Sticky blurred header + animated mobile menu
- Platform tutorial cards with hover states
- Native HTML5 video players (no autoplay)
- Scroll-reveal animations via `IntersectionObserver`
- Back-to-top button
- Responsive layout from ~320px to large desktops
- Accessible focus states and `prefers-reduced-motion` support

## Tech

- HTML5, CSS3, Vanilla JavaScript only
- Inter font via Google Fonts
- No frameworks or UI libraries
