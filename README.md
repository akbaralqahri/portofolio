<a href="https://akbaralqahri.github.io/portofolio/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="asset/readme/banner-malam.webp">
  <img src="asset/readme/banner-senja.webp" width="100%" alt="The portfolio's landscape: a mountain valley at sunset, or under an aurora in dark mode, with the name Muhammad Ali Akbar Al-Qahri above it.">
</picture>
</a>

# Portfolio

The source of **[akbaralqahri.github.io/portofolio](https://akbaralqahri.github.io/portofolio/)**, my portfolio as a Data & AI Engineer.

The whole page is one evening. It opens at golden hour, the sun sets as you scroll, and it ends at night under an aurora.

- **Drawn in code.** The sky, mountains, and foreground are three live canvases, not image files.
- **Lights you can open.** Every light in the valley stands for a project, dashboard, certificate, or award.
- **Play the evening.** A 15-second time-lapse from golden hour to night, with optional generated sound.
- **No build step.** Plain HTML, CSS, and JavaScript, served by GitHub Pages.

## Run it locally

```bash
git clone https://github.com/akbaralqahri/portofolio.git
cd portofolio
python -m http.server 8000
```

Then open http://localhost:8000.

## Where things are

| Path | What it holds |
|---|---|
| `index.html` | The page: styles, layout, and the landscape engine |
| `js/portfolio-data.js` | All content: projects, dashboards, experience, skills, certificates |
| `asset/` | Photo, icons, and project previews |
| `dashboard/` | Dashboard images |

To add or change a project, edit `js/portfolio-data.js`. The page renders everything from it.

## Contact

[LinkedIn](https://www.linkedin.com/in/akbaralqahri/) · [akbaralqahri@gmail.com](mailto:akbaralqahri@gmail.com)

© 2026 Muhammad Ali Akbar Al-Qahri
