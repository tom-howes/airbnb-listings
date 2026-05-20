# SF Airbnb Listings

A web page that fetches and displays San Francisco Airbnb listings from a local JSON file using the browser's `fetch` API.

🔗 **Live demo:** [https://YOUR-USERNAME.github.io/YOUR-REPO-NAME](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME)
_(Replace with your actual GitHub Pages URL after deploying)_

---

## Features

- Listings are loaded with `fetch` and `await` from `airbnb_sf_listings_500.json` (first 50 shown)
- Each card displays:
  - Thumbnail photo
  - Name, price, and star rating
  - Host name and photo
  - Short description
  - Key amenities (Wifi, Kitchen, etc.)
  - Link to the Airbnb listing
- Sort by price or rating
- Filter by room type
- **Creative addition:** a "Good for" tag on each card (families, couples, or solo travelers) based on the listing's guest capacity and description

---

## How to run locally

1. Clone this repo and place `airbnb_sf_listings_500.json` in the same folder as `index.html`.

2. Start a local server — this is required because browsers block `fetch` on `file://` URLs:

   ```bash
   python3 -m http.server 8080
   ```

3. Open [http://localhost:8080](http://localhost:8080) in your browser.

---

## File structure

```
.
├── index.html                    # Page structure and JavaScript
├── style.css                     # All styling
├── airbnb_sf_listings_500.json   # Data file (add your own copy)
└── README.md
```

---

_Made by Tom Howes — CS5610 Web Development class_
