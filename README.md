# 🍽 MealCraft — Monthly Meal Plan Booking Module

A fully functional meal plan subscription system built with vanilla HTML, CSS, and JavaScript. No backend required — data persists in `localStorage`.

## ✨ Features

- **Weekly Menu Display** — 7 days × 3 meals (Breakfast / Lunch / Dinner) with Veg/Non-Veg tags
- **3 Subscription Plans** — Basic (₹2000), Healthy (₹3000), Choice (₹4000)
- **Booking Form** — Name, Phone, Start Date, Plan, Meal Preference
- **Duplicate Prevention** — Same phone number cannot book twice
- **Form Validation** — All fields required, phone must be 10 digits
- **Admin Panel** — View all bookings, stats (total, veg count, revenue)
- **Persistent Storage** — Bookings saved in `localStorage`

## 🚀 Quick Start

### Option 1 — Open directly
Just open `index.html` in any modern browser. No server needed.

### Option 2 — Local server (recommended)
```bash
npx serve .
# or
python3 -m http.server 8080
```
Then visit `http://localhost:8080`

## 📁 Project Structure

```
meal-plan-booking/
└── index.html    # Entire app in a single file
```

## 🌐 Deploying

### Netlify (drag & drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag the `meal-plan-booking/` folder onto the deploy area
3. Get a live URL instantly

### Vercel
```bash
npm i -g vercel
cd meal-plan-booking
vercel
```

### GitHub Pages
1. Push this folder to a GitHub repo
2. Go to Settings → Pages → Deploy from `main` branch
3. Your site will be live at `https://<username>.github.io/<repo>`

## 📸 Pages / Tabs

| Tab | Description |
|-----|-------------|
| **Menu** | Browse 7-day meal calendar with day switcher |
| **Plans** | Compare & select Basic / Healthy / Choice |
| **Book Now** | Fill booking form and subscribe |
| **Admin** | View all subscriptions and revenue stats |

## 🛠 Tech Stack

- HTML5 / CSS3 / Vanilla JS
- Google Fonts (Playfair Display + DM Sans)
- `localStorage` for data persistence

## 📋 Assignment Checklist

- [x] Weekly menu with 7 days, 3 meals/day
- [x] Item name and type (Veg/Non-Veg) shown
- [x] 3 plans with prices (Basic/Healthy/Choice)
- [x] Booking form: name, phone, start date, meal preference
- [x] Duplicate booking prevention (by phone number)
- [x] All field validation
- [x] Data storage (localStorage)
- [x] Admin panel: all subscriptions with user, plan, status
- [x] Stats: total bookings, veg count, revenue
