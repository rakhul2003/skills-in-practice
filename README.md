# Rakhul M · Skills in Practice

A responsive personal profile card built with OpenAI Codex for the AveFold Software Engineer practical assignment. Select one of Rakhul’s three skills to read about the engineering decision behind a real project and see its outcome.

| Skill | Project | Illustration |
| --- | --- | --- |
| Computer Vision | Garment print inspection at RDX Digital Technologies | Move across the print to inspect its alignment and emphasize a mismatch. |
| Generative AI & RAG | Enterprise document question answering | Follow the keyword and semantic retrieval paths to a cited passage. |
| Full-Stack Development | Jewellery billing and inventory management | Trace a receipt line to its corresponding inventory row. |

## Run locally

Open `index.html` directly in a modern browser. The page works offline and requires no installation. To preview it over HTTP with Python 3, run the following command from the project directory.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/). Press Ctrl+C in the terminal to stop the server.

## Project structure and technologies

| File | Purpose |
| --- | --- |
| `index.html` | The complete webpage, including semantic HTML, CSS, JavaScript and three inline SVG illustrations. |
| `README.md` | Setup, implementation notes, verification results and publishing instructions. |
| `.gitignore` | Excludes the local debug log from Git. |

The webpage uses system fonts and native browser APIs. It has no runtime dependencies, build step, API keys or backend. The technologies mentioned in the three project stories describe those projects.

## How it works

- **Skill selection.** Each native button identifies its article through `aria-controls`. A single selection function shows the chosen article, hides its siblings and updates each button’s `aria-pressed` state. A polite live region contains the active story. Tab moves between buttons, and Enter or Space activates them.
- **Themes.** CSS custom properties define the palettes. On first use the page follows the device preference. An explicit choice takes priority and is stored locally when the browser permits it. With storage blocked, the toggle still works for the current visit.
- **Illustrations.** A shared handler converts screen coordinates into the SVG’s coordinate system, keeping pointer and tap positions accurate as the layout changes. Each project interprets those coordinates differently. A pending animation frame uses the latest position, so a burst of input produces at most one drawing update per frame. Changing projects cancels pending work and clears the old highlight.
- **Mobile and accessibility.** At widths up to 45rem the skill buttons share one row and the illustration spans the project card. Touch users tap to inspect and swipe to scroll. Reduced-motion mode keeps the inspection frame stationary and applies highlight changes immediately. The written project descriptions remain available independently of the illustrations.

## Verification

The final review used automated browser sessions in Chromium and WebKit. Playwright was used for verification only.

| Area | Result |
| --- | --- |
| Entry points | Loaded the local file and the HTTP preview. Both the server root and `/index.html` returned HTTP 200 and the exact bytes of the project file. |
| Mobile layout | Checked all three projects at 320, 360, 390, 430, 512, 600 and 720 CSS pixels in both themes and motion settings. Titles fit within two lines, controls were at least 44 px high, and there was no horizontal overflow. |
| Desktop appearance | Chromium screenshots at 768 and 1280 px matched the approved desktop renders for all three projects in both themes. |
| Input and state | Verified mouse and touch highlights, reset behavior, skill switching, theme restoration after reload and fallback with storage blocked. An emulated Chromium swipe starting on the diagram scrolled the page. |
| Accessibility | Checked keyboard activation, visible focus, pressed states, ID references, reduced motion and reflow at 200% CSS scale. The lowest measured text contrast among the tested foreground/background pairs was 6.64:1 in light mode and 6.94:1 in dark mode. |
| Runtime | Browser checks reported no console errors, uncaught page exceptions, failed requests or external asset requests. In Chromium, each diagram processed a burst of 200 pointer events in one drawing update. |

For a quick repeat check, select Full-Stack Development, tap the inventory diagram, switch themes and confirm that the same story remains selected. Reload to check the theme preference, then use Tab and Space to select another skill. At a phone width, swipe upward starting on the illustration to check scrolling.

The final suite used browser emulation for touch. Physical-device testing of the final revision, screen-reader speech, native browser zoom and Firefox remain unverified. Theme persistence on local files depends on browser storage policy.

## GitHub Pages

When ready to publish, put the project files at the root of a public GitHub repository. In **Settings → Pages**, choose **Deploy from a branch**, select the branch containing `index.html` and the **/(root)** folder, then save. After deployment, open the published URL and check theme switching and project selection. [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
