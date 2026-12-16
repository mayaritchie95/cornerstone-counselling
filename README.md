# Cornerstone Counselling

Website for Cornerstone Counselling Services — Jeff Watson, Registered Psychotherapist (Qualifying), Burlington, Ontario and online across Ontario.

## Structure
- `index.html` — homepage
- `services.html` + `individuals.html`, `couples-family.html`, `youth.html`, `mens-mental-health.html`, `faith-spiritual.html` — services
- `about.html` — about Jeff
- `contact.html` — contact & booking
- `css/style.css` — shared stylesheet
- `img/` — images (logo, photos, insurance logos, video posters)
- `vid/` — video files

## Running locally
It's a static site. Serve the folder with any static server, e.g.:

```
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploying
Upload the whole folder to any static host (GitHub Pages, Netlify, etc.) with `index.html` at the root.
