# ConveneSpace

A responsive, browser-based prototype for discovering convention halls across India. Built as a static website with plain HTML, CSS, and JavaScript so it can be opened locally or deployed to GitHub Pages without a build step.

## Run locally

Open `index.html` in a modern browser. For local server behavior, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Included in this demo

- India-wide state and city selectors with sample venue listings
- Responsive venue cards, category filters, shortlist hearts, and transparent sample estimates
- Illustrative CSS hall preview (not a true 3D scan)
- Interactive monthly calendar with sample booked dates
- Time-slot and percentage-of-space selectors with estimate breakdown
- Demo booking request form and confirmation (no payment, no real reservation, no backend)
- Mobile navigation and responsive layout

## Important demo limitations

All venue details, ratings, prices, and availability are sample data. Booking requests are not sent to venues or stored on a server. No money is collected. Do not treat this prototype as a live booking service.

To launch a real marketplace, connect a backend and database, verify venue operators, implement secure availability locking and booking workflows, define tax/cancellation rules, and add payment processing only when desired. Never put private credentials in client-side code.
