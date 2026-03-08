# Nasimah Curry - Modeling Website

A sleek, elegant website for model Nasimah Curry featuring a portfolio and online store for posing courses.

## Features

- **Portfolio** — Showcase modeling work and bio
- **Online Courses** — Posing Mastery course for models to purchase
- **Contact** — Booking and collaboration inquiries
- **Accessible** — Semantic HTML, ARIA labels, schema.org markup for agents
- **Responsive** — Mobile-friendly design

## Customization

### Course Purchase Link
Edit `courses.html` and update the purchase button URL (line ~60) to your actual Gumroad, Stripe, or PayPal link:
```html
<a href="YOUR_PAYMENT_LINK" ...>
```

### Images
Replace placeholder images with your own:
- Hero/About: Add your portrait to `img/home/` or `img/about/`
- Course card: Add course thumbnail to `img/home/`
- Update the `src` attributes in the HTML files

### Contact Email
Update the email in `contact.html` from `contact@nasimahcurry.com` to your actual email.

## Tech

- Static HTML/CSS/JS
- No build step required
- Deploy to Vercel, Netlify, or any static host
