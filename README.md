# BiSS — Because I Said So

> Honest stories from real, verified people.

A working **desktop browser prototype** for a verified-human review and curation platform. Four standalone HTML pages, fully linked, that demonstrate the entire product:

- **Home, Discover, Subject profiles, ghost pages, Founding 50, chat with live moderation, profile**
- **Celebrity routes** — curator profiles with gold-tier verification
- **Conversational list-builder** — chat that turns "I visited X, Y, and Z" into shareable lists with Google Maps routes
- **List detail** — Spotify-style place lists with smart route optimization

Zero build step. Open `index.html` in any browser.

---

## 📁 Files

| File | What it is |
|---|---|
| `index.html` | Main app — Home, Discover, Subject, Profile, Chat with moderation |
| `biss_celebrity_page.html` | Mira Vale's verified celebrity curator profile + tour calendar |
| `biss_chat_listbuilder.html` | Conversational list-building from a trip story (Oxford example) |
| `biss_list_detail.html` | List view with map and Google Maps smart route (Istanbul burgers) |

All four are linked together — clicking the relevant CTAs in `index.html` opens the others.

---

## 🚀 Run it locally

Just double-click `index.html` to open it. For the inter-page links to work, all four `.html` files must sit in the same folder.

For a "real server" feel:

```bash
python3 -m http.server 8000
# or
npx serve
```

Then open `http://localhost:8000`.

---

## 🌐 Deploy

### GitHub Pages (auto-deploys on push)
1. Push these files to the `main` branch
2. **Settings → Pages → Source: GitHub Actions**
3. The included workflow handles the rest. Live at `https://YOUR_USERNAME.github.io/REPO_NAME/` in about 90 seconds.

### Netlify (drag and drop)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag this whole folder onto the page
3. Done — instant public URL

### Vercel
```bash
npm i -g vercel && vercel
```

---

## 🧠 What this product is

BiSS is a verified-human review platform built on three principles:

1. **Every reviewer is a real person.** Green ✓ for ID-verified humans, gold ★ for verified celebrities. No paid checkmarks, no anonymous bot floods.
2. **Ghost pages.** A subject's BiSS page stays private until 50 verdicts have been written about it. The first 50 contributors become the permanent **Founding 50** with their names stamped on the page forever.
3. **AI moderation that protects, not censors.** Profanity stays (people swear). Slurs, threats, and personal info get replaced with friendly `[personal stuff]`, `[scary stuff]`, `[mean stuff]` tags. Authenticity scored 1–100 per verdict.

### Three account types

- **Regular humans** (`@simgeh`) — Green ✓, ID-verified, write verdicts, build lists, earn Founding 50 badges
- **Celebrity curators** (Mira Vale) — Gold ★, identity verified through agent/management, primarily publish city routes and tour-stop lists
- **Brands** — Coming next; verified business accounts with intelligence dashboard

---

## 🎨 Design system

| Token | Value | Purpose |
|---|---|---|
| Coral | `#FF385C` | Primary, CTAs (Airbnb-inspired) |
| Green | `#008A05` | Verified human ticks |
| Gold | `#D4A437` | Verified celebrity stars |
| Ink | `#222222` | Body text |

**Fonts:** DM Sans (UI) + Playfair Display italic (celebrity/editorial)

---

## ⚖️ License

MIT — see `LICENSE`.

---

Built as a prototype.
