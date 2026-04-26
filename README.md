# go · startpage

> A minimal, zen browser start page — single HTML file, zero dependencies, self-hosted.

![screenshot](go-01.png)

---

## Features

- **Adaptive background** — drop `image01.webp`, `video01.mp4`, etc. into `site/` and they're picked up automatically. No config required.
- **Zen gradient fallback** — 8 hand-tuned dark gradients when no media is present
- **Spotlight search** — DuckDuckGo with live autocomplete, blur overlay on focus
- **Bang commands** — `!g`, `!yt`, `!gh`, `!hub`, `!mdn`, `!r`, `!so` and more
- **Bookmarks** — `!bm` to search your `bookmarks.json` inline, with optional NSFW flag
- **Day / night theme** — automatic based on local time (21h–5h → night)
- **Luminance sampling** — text color (white/black) adapts to background brightness
- **Floating particles** — 65 ambient canvas particles, color-adaptive
- **Glass morphism UI** — clock + search bar with `backdrop-filter` blur, Apple Vibrancy-inspired
- **Mobile ready** — responsive layout, 16px input to avoid iOS zoom
- **Cellular-aware** — skips video probing on mobile data connections
- **CSP hardened** — strict Content-Security-Policy meta tag out of the box

---

## Structure

```
go-startpage/
├── compose.yaml        # Docker Compose stack (nginx:alpine + Traefik labels)
└── site/
    ├── index.html      # The entire app — HTML, CSS, JS in one file
    ├── bookmarks.json  # Your bookmarks (edit freely, no rebuild needed)
    ├── image01.webp    # Background images  → image01–image99
    ├── image02.jpg     #                      (.webp / .jpg / .jpeg / .png / .avif)
    ├── video01.mp4     # Background videos  → video01–video99
    └── ...             #                      (.mp4 / .webm)
```

---

## Quick start

### Local (no Docker)

```bash
cd site
python -m http.server 8080
# → http://localhost:8080
```

> Video autoplay may be blocked on `localhost` in some browsers — works as expected over HTTPS in production.

### Docker + Traefik

1. Copy `compose.yaml` and `site/` to your server
2. Edit the two placeholders in `compose.yaml`:
   - `your.domain.com`
   - `your-certresolver`
3. Run:

```bash
docker compose up -d
```

---

## Configuration

### Page title

In `site/index.html`:

```js
const PAGE_TITLE = 'go · startpage'; // ← change this
```

### Background media

Drop files into `site/` following the naming convention — no code changes needed:

| Pattern | Format priority |
|---|---|
| `image01` … `image99` | `.webp` → `.jpg` → `.jpeg` → `.png` → `.avif` |
| `video01` … `video99` | `.mp4`, `.webm` |

The page probes files via parallel HEAD requests on load and picks one at random.

### Bookmarks (`bookmarks.json`)

```json
[
  { "title": "GitHub",     "url": "https://github.com",       "tags": ["Dev"] },
  { "title": "Your NAS",   "url": "http://192.168.1.x",       "tags": ["Homelab"] },
  { "title": "Private",    "url": "https://example.com",      "tags": ["nsfw"], "nsfw": true }
]
```

- `title` and `url` are required
- `tags` are optional — searchable and displayed in the dropdown
- `nsfw: true` — hidden by default, accessible via `!bm !nsfw`

Edit `bookmarks.json` directly on the server — no restart needed, the file is served statically.

### Bang commands

| Bang | Target |
|---|---|
| `!g` | Google |
| `!yt` | YouTube |
| `!gh` | GitHub |
| `!az` | Amazon |
| `!wiki` | Wikipedia |
| `!maps` | Google Maps |
| `!img` | Google Images |
| `!r` | Reddit |
| `!so` | Stack Overflow |
| `!mdn` | MDN |
| `!npm` | npm |
| `!hub` | Docker Hub |
| `!bm` | Bookmarks |
| `!bm !nsfw` | NSFW bookmarks only |

To add your own, edit the `BANGS` array in `index.html`:

```js
{ bang: '!ex', label: 'Example', url: 'https://example.com/search?q=' },
```

---

## Docker — security profile

The included `compose.yaml` runs nginx with a hardened profile:

| Measure | Detail |
|---|---|
| `read_only: true` | Container filesystem is read-only |
| `no-new-privileges: true` | No privilege escalation |
| `cap_drop: ALL` | All Linux capabilities dropped |
| Volume `:ro` | `site/` mounted read-only |
| `tmpfs` | `/tmp`, `/var/cache/nginx`, `/var/run` in-memory only |
| CSP meta tag | `default-src 'self'`, connect limited to DuckDuckGo autocomplete |

---

## Dependencies & licenses

| Component | License |
|---|---|
| [Cormorant Garant](https://fonts.google.com/specimen/Cormorant+Garant) | SIL Open Font License 1.1 |
| [Jost](https://fonts.google.com/specimen/Jost) | SIL Open Font License 1.1 |
| [DuckDuckGo Autocomplete API](https://duckduckgo.com) | Public, no API key required |
| Vanilla HTML / CSS / JS | — |

No build tools. No npm. No framework.

---

## License

[PolyForm Noncommercial 1.0.0](LICENSE) — free for personal and non-commercial use.

---

## AI Disclosure
The front-end (HTML/CSS) was built with AI assistance.
