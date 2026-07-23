# Fire One Canteen — Website

Single-page marketing site for **Fire One Canteen**, the food truck & catering arm of [Fire One](https://thefireone.com), the restored 1934 firehouse event center in Warrington, PA.

## What's here
- `index.html` — the entire site (plain static HTML, inline styles).
- `assets/` — logo badge, truck photo, and food photography.

No build step, no dependencies. Just static files.

## Run locally
Open `index.html` in a browser, or serve the folder:
```
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy
Any static host works (GitHub Pages, Netlify, Vercel, cPanel).

**GitHub Pages:** push these files to a repo, then Settings → Pages → Deploy from branch → `main` / `/root`.

## Notes
- **Order Online** buttons link to Toast: `order.toasttab.com/online/fire-one-kitchen-new-2099-maple-avenue`.
- The AI concierge widget loads live from its CDN via the script tag in `<head>` — it always picks up the latest widget version. Do not inline/bundle it.
- The Catering section has a placeholder (`[ LEAD CAPTURE WIDGET GOES HERE ]`) for embedding a lead-capture form.
- "Find the Truck" cards contain placeholder schedule text to fill in.
