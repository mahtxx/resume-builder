# Resume Builder

Build a professional resume with live preview, two templates, and one-click print/PDF export.

🔗 **[Live Demo](https://mahtxx.github.io/resume-builder/)**

## Features

- 📄 2 templates: Classic (clean blue) and Modern (dark header, sidebar layout)
- 👤 Personal info: name, title, contact details, summary
- 💼 Experience section with unlimited entries
- 🎓 Education section with unlimited entries
- 🛠 Skills as comma-separated tags
- 👁 Live preview updates instantly as you type
- 🖨 Print to PDF via browser print dialog

## How to Customize

### Add a new section (e.g. Projects)
1. Add input fields in the form panel
2. Add a `projectItems` array in the script
3. Render it in `renderResume()`:
```js
const projects = projectItems.map(p => `
  <div class="exp-item">
    <div class="item-title">${p.name}</div>
    <div class="item-sub">${p.tech}</div>
    <div class="item-desc">${p.desc}</div>
  </div>`).join('');
```

### Change the accent color
Find all `#0ea5e9` / `#38bdf8` in the resume CSS and replace:
```js
// In renderResume(), replace colors:
// Classic blue → green:
// #0ea5e9 → #16a34a
// #38bdf8 → #22c55e
```

### Pre-fill with your own data
Update the `expItems` and `eduItems` arrays at the top of the script with your real data.

### Add a photo
In `renderResume()`, add an `<img>` to the header section:
```js
`<img src="${photo}" style="width:80px;height:80px;border-radius:50%;object-fit:cover">`
```

## Tech Stack
- Vanilla HTML/CSS/JS
- No frameworks, no backend
- Uses browser `window.print()` for PDF export
