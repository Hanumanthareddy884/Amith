# Amith
# Navya G.M. & Amith T. — Engagement Celebration Website

A luxury, romantic digital engagement invitation for **Navya G.M. & Amith T.**, built with an ivory, champagne gold, blush pink, and soft beige aesthetic.

## Event Details
- **Couple:** Navya G.M. & Amith T.
- **Date & Time:** Monday, 28th December 2026 • 10:30 AM onwards (Lunch: 12:30 PM onwards)
- **Venue:** Vismaya Party Hall, 1268, Magadi Main Rd, Govindaraja Nagar, Vijayanagar, Bengaluru, Karnataka 560040
- **Family Contacts:** +91 98454 39984 / +91 99454 29447

## Features
- **Hero Section:** Full-screen floral mandap backdrop, couple typography, parents' blessings, live countdown, floating heart animations, and smooth-scroll navigation.
- **Our Story Timeline:** Four-chapter journey (*How We Met*, *First Date*, *Special Moments*, *The Proposal*) with scroll-reveal animations.
- **Live Event Countdown & Calendar Export:** Real-time countdown (`Days`, `Hours`, `Minutes`, `Seconds`) to December 28, 2026 at 10:30 AM IST, plus a one-click `.ics` calendar download.
- **Engagement Details & Interactive Map:** Ceremony schedule, copyable venue address, Google Maps directions link, and an interactive Leaflet map pinned to Vismaya Party Hall.
- **Masonry Photo Gallery:** Category filters (`All`, `Couple`, `The Rings`, `Decor & Dining`) and a full-screen lightbox modal with keyboard navigation.
- **RSVP & Guestbook Wishes:** Interactive RSVP form saving responses and wishes locally in the browser (`localStorage`), with confetti confirmation and a live attending guest counter.
- **Dress Code & Gift Guide:** Traditional Festive & Pastel Elegance palette swatches and gift preference note.
- **Direct Contact:** One-tap Call and WhatsApp buttons for family contacts.

## Tech Stack
- **Markup & Styling:** HTML5, Tailwind CSS (CDN), Google Fonts (`Cormorant Garamond` & `Inter`)
- **Interactivity & Maps:** Vanilla JavaScript, Leaflet (`1.9.4`) with ArcGIS World Street Map tiles, Lucide Icons (`0.460.0`), Canvas Confetti (`1.9.3`)
- **Assets:** Separate HTML, CSS, and JavaScript files; images remain embedded

## Getting Started & Deployment
1. **Preview Locally:** Open `engagement_celebration.html` directly in any modern web browser.
2. **Deploy for Free:**
   - **Netlify Drop:** Drag and drop the folder containing the HTML, CSS, and JavaScript files at `https://app.netlify.com/drop`.
   - **GitHub Pages / Vercel:** Rename `engagement_celebration.html` to `index.html`, keep the CSS and JavaScript files beside it, push the folder, and enable static hosting.

> **Note:** RSVP submissions are currently stored client-side in `localStorage`. To collect responses centrally across guests, connect the form submit handler to a backend or form service (such as Formspree, Supabase, or Google Apps Script).

---
Made with Love ❤️
