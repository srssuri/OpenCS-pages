# OpenCS Pages

**Create a page that feels like you.**

OpenCS Pages is a free, browser-based profile page builder. Customize your identity, style your page, add social links and music, preview the result live, then export it as a standalone HTML file.

> Current status: frontend prototype. Profile data is stored locally in your browser.

## Features

- Profile identity: username, bio and Discord user ID field
- Avatar and background image uploads
- Appearance controls: accent color, glass effect, dimming and blur
- Animated studio with smooth page transitions, glow effects and hover motion
- Reduced-motion accessibility support
- Optional pixel styling, snow and star effects
- Social link editor with platform presets
- Music player with track title, direct audio URL or local audio upload
- Standalone profile export with an embedded music player
- Live profile preview
- Three visual presets
- Export a standalone profile as HTML
- Import and export profile data as JSON
- Local browser saving and restorable snapshots
- Responsive studio layout

## Getting started

### Use the hosted version

When GitHub Pages deployment is enabled, open:

**https://srssuri.github.io/OpenCS-pages/**

### Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Customize your page in the studio.

No package manager, build step or server is required for the current prototype.

## Music notes

Audio can be added with a direct MP3, OGG or WAV URL, or by uploading a local audio file up to 8 MB. Uploaded audio is stored in the profile data and included in exported HTML, which can make exports larger.

Autoplay is only a best-effort option. Browsers commonly block autoplay with sound until a visitor interacts with the page, so visitors can always use the player controls.

Only add audio you have the right to use.

## Data and privacy

The current version is local-first. Profile settings and snapshots are saved in the browser's `localStorage`. Uploaded images are resized in the browser before being stored in the profile.

- No account system or cloud sync is included yet.
- Data does not automatically move between browsers or devices.
- Export a JSON backup if you want to keep or transfer your work.
- A generated HTML profile is a standalone export; it is not automatically published to its own public URL.

## Current limitations

The following require a future backend or additional hosting infrastructure:

- User accounts and authentication
- Cloud profile storage and synchronization
- Public profile URLs and custom domains
- Hosted media uploads
- Discord OAuth and verified live presence
- Real profile view analytics

The analytics area does not invent or simulate visitor numbers.

## Project structure

```text
.
├── .github/
│   └── workflows/
│       └── static.yml
├── index.html
└── README.md
```

## Development

The default `main` branch contains the deployable studio. The `v2-dev` branch is kept for ongoing development.

## License

No license has been added yet. Until a license is published, the default copyright rules apply and reuse is not automatically granted.
