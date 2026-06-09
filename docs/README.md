# packetsandvibes.io

Personal landing page for [packetsandvibes.io](https://packetsandvibes.io).

Built with plain HTML/CSS/JS. Hosted on GitHub Pages.

> Learning out loud. On the path to networking enlightenment.

---

## Stack

- Pure HTML, CSS, JS — no frameworks, no build step
- Hosted: GitHub Pages
- Domain: Namecheap → GitHub Pages (CNAME + A records)
- Fonts: JetBrains Mono + Syne (Google Fonts)

## Local preview

Just open `index.html` in a browser. No build step needed.

## DNS setup (Namecheap)

To connect `packetsandvibes.io` to GitHub Pages:

**A records** (apex domain → GitHub Pages IPs):
```
@ → 185.199.108.153
@ → 185.199.109.153
@ → 185.199.110.153
@ → 185.199.111.153
```

**CNAME record** (www subdomain):
```
www → packets-and-vibes.github.io
```

Then in GitHub repo Settings → Pages → Custom domain → enter `packetsandvibes.io` and enable Enforce HTTPS.
