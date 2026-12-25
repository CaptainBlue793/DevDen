<div align="center">

<img src="images/logo.svg" width="96" alt="DevDen logo">

# DevDen

**Palak Deb Patra's portfolio, built to look and feel like a terminal.**

<a href="https://palakdebpatra.com/"><b>▶ Visit The Site</b></a>

<sub>React, TypeScript and Vite · <a href="docs/deployment.md">Deployment</a> · <a href="docs/content-sources.md">Content Sources</a></sub>

</div>

<p align="center">
  <a href="https://palakdebpatra.com/"><img src="images/screenshot.png" width="880" alt="The DevDen welcome screen: a small television with a face, the words Step Into My DevDen, and buttons for six sections"></a>
</p>

## What's On It

Six sections cover Skills, Resume, Experience, Projects, Publications and Activities.

- **Projects explained.** Each one has screenshots, how it works and a link to the code.
- **CVs to read or download**, without needing a Google account.
- **Works on phones and computers**, and with a keyboard alone.
- **Follows your settings.** It matches your light or dark theme, and cuts the animation if you've asked
  for less motion.

## Run It Locally

You need [Node.js](https://nodejs.org) 22.12 or newer. Then run:

```bash
git clone https://github.com/CaptainBlue793/DevDen.git
cd DevDen
npm ci
npm run dev          # opens at http://127.0.0.1:3000
```

If PowerShell blocks `npm`, use `npm.cmd` instead.

## Where To Edit

| To Change | Edit |
|---|---|
| Profile, skills, experience, projects and CV links | [`src/content.ts`](src/content.ts) |
| Layout and behaviour | [`src/App.tsx`](src/App.tsx) |
| Colours and styling | [`src/styles.css`](src/styles.css) |
| CV files and images | [`public/`](public/) |
| Browser tests | [`tests/`](tests/) |

## Check Your Changes

```bash
npm run lint
npm run build                       # writes the finished site to dist/
npx playwright install chromium     # first time only
npm test
```

To look at the finished site, stop the development server and run `npm run preview`.

## How It Is Published

<p align="center">
  <img src="images/diagrams/01-publishing.svg" alt="How DevDen is published: pushing to main checks the code and also starts a workflow in the captainblue793.github.io repository, which builds DevDen and publishes it through GitHub Pages at palakdebpatra.com">
</p>

<p align="center"><sub>🟦 your change · 🟩 automatic steps · 🟧 hosting · 🟥 the live site</sub></p>

1. **Push.** A push to `main` checks the code and starts publishing.
2. **Build.** [`captainblue793.github.io`](https://github.com/CaptainBlue793/captainblue793.github.io)
   builds DevDen from `main`.
3. **Publish.** GitHub Pages serves it at [palakdebpatra.com](https://palakdebpatra.com/).

Only pushes to `main` change the live site. The [deployment notes](docs/deployment.md) cover the setup,
the access token it needs, and how other projects can share the domain, as
[The Engineering Atlas](https://palakdebpatra.com/palak-engineering-atlas/) does.

## Credits

Third-party icons are credited in
[`public/third-party-notices.txt`](public/third-party-notices.txt).
