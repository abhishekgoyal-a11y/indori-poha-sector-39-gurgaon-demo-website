# Indori Poha: demo website

One-page static site for **Indori Poha** (by Food N Friends), a breakfast cart at Unitech Cyber Park,
Sector 39, Gurugram ([Google Maps](https://www.google.com/maps?cid=4042909842202912645)).

## Run it

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

## Files

| Path | Purpose |
|------|---------|
| `index.html`, `styles.css`, `main.js` | The site. Opening hours are at the top of `main.js` and in `index.html` |
| `effects.js` | Decorative motion only; the site works without it |
| `assets/originals/` | Source photos. After adding one: `npm install && npm run assets` (needs `cwebp`) |

## Where the details came from (1 January 2027)

- **Google Maps profile:** name, address, phone, hours, 4.3 rating from 30 reviews, and the sign photo.
- **The cart's sign:** Special Indori Poha, Chivda, Food N Friends, "The Real Taste, Real Yummy".
- **[Yappe listing](https://yappe.in/haryana/gurugram/indori-poha/1048278)** for a Sector 31 stall with the
  same phone number and sign: the poha and cart photos, and the three guest reviews, which are quoted
  exactly and labelled with their stall and date.
- `chivda.jpg` is **illustrative**: [Chivda](https://commons.wikimedia.org/wiki/File:Chivda.JPG) by Kajori.p,
  CC BY-SA 4.0, resized. Keep the footer credit while this photo is used.

## Confirm with the owner before go-live

- Prices. None are current: a 2019 review mentions ₹30 and ₹40 plates.
- Anything else they sell, such as chai or jalebi.
- Whether the Sector 31 stall is still running, and that both stalls are theirs.
- Hours for every day. Google Maps showed only Friday (8 AM to 2 PM).
- Permission to use the photos.
