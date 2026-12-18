# Pai Loess Resort — Room & Price Compare

Static site: room photos, Agoda vs Booking.com reference prices, date-aware deep links, Google Maps + GPS.

- `index.html` — whole site (HTML/CSS/JS, no build step)
- `data/photos.json` — photo URLs per room (source: Booking.com / Agoda listing)

Update prices: edit `ROOMS` in `index.html` (`agoda.price`, `booking.price`).
Deploy: push to GitHub → import repo in Vercel (Framework: Other, no build command).
