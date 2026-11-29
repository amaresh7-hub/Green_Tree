# The Green Trees Initiative

A responsive website for a fictional environmental non-profit that empowers communities, particularly women, to conserve the environment and improve livelihoods, using tree-planting as an entry point.

Built mobile-first with plain HTML and CSS (Flexbox and Grid). No frameworks, no build step.

## Live site

- **Hosted site (Netlify):** `ADD-YOUR-NETLIFY-URL-HERE`
- **Repository (GitLab):** `ADD-YOUR-GITLAB-REPO-URL-HERE`

## Pages

| Page | File | Description |
| --- | --- | --- |
| Home | `index.html` | The issue, how the organization helps, and latest news and events |
| Donation (Get involved) | `donation.html` | Ways to get involved and donate |
| About us | `about.html` | Mission and values, team, impact numbers, story cards and newsletter sign-up |

All pages are linked together through the header navigation and the footer links.

## Design references

- Adobe XD wireframes: https://xd.adobe.com/spec/a75faa97-2d9f-401c-6140-8fac4a6601aa-d16e/grid/
- Project assets: https://drive.google.com/drive/folders/1raP7YpOF4knQnX7UWOYJYoTU4KSGJAyy?usp=share_link

## Responsive approach

The site is written mobile-first, then enhanced for larger screens with `min-width` media queries:

| Screen | Breakpoint |
| --- | --- |
| Mobile | default styles (below 48rem) |
| Tablet | `min-width: 48rem` (768px) |
| Desktop | `min-width: 64rem` (1024px) |

The desktop layouts follow a 1440px design, with page content centred in a 70rem (1120px) container.

## Project structure

```
.
├── index.html          # Home page
├── donation.html       # Donation page
├── about.html          # About us page
├── css/
│   ├── style.css       # Common styles shared by every page
│   └── about.css       # Structural styles for the About us page only
├── assets/             # Images and icons (including @2x / @3x versions)
├── README.md
└── .gitignore
```

## CSS approach

- **Common `style.css`** is included on every page and holds the shared, reusable classes: variables, header, hero, buttons, badges, newsletter and footer.
- **Page CSS** (for example `about.css`) holds the structural styles for that page only.
- Layout is done with Flexbox and Grid. Positioning (`relative` / `absolute`) is used only where elements need to overlap, such as the hero card and tab, or the carousel arrow.
- Font sizes use `rem`. Breakpoints use `rem` as well.
- `<picture>` elements serve different image sizes for different screens, for example the About hero uses the `@3x` image on desktop.

## Run it locally

No install needed. Either open `index.html` in a browser, or serve the folder:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then open http://localhost:8000.

## Deployment

The site is hosted on Netlify as a static site.

- **Build command:** none
- **Publish directory:** `.` (the project root)
- **Branch:** `master`

## Notes

- File and folder names are case-sensitive on Netlify, so image paths in the HTML must match the file names exactly.
- Text on the About page (the values, team members and story cards) is placeholder copy from the design.
