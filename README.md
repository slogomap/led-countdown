# LED Countdown

A futuristic seven-segment LED countdown clock that runs entirely in the browser.

## Deploy to GitHub Pages

1. Create a new GitHub repository and upload the files in this folder (`index.html`, `.nojekyll`, `README.md`) to the root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
4. After a minute, the site is live at `https://<your-username>.github.io/<repository-name>/`.

No build step, server or API keys are needed. The whole app is one `index.html` file with its CSS and JavaScript included.

## Features

- Live clock (12h/24h), New Year countdown to 1 January of the next year, and event and birthday countdowns.
- Colour styles, including green, selectable from the style menu.
- Fullscreen (F), mute (M), and auto-hiding controls on the running screen.
- Settings are saved in the browser's local storage.

## Privacy

Nothing is sent to a server. Saved countdowns and style choices stay in the visitor's browser.
