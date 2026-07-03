# 🥦 MandiBhav — Live Mandi Prices

A single-page web app for comparing live vegetable, fruit, and grocery prices across local *mandis* (wholesale markets) in India. Vendors register and publish daily prices; buyers browse, compare across mandis, view price trend charts, and set price-drop alerts.

**[Live Demo](#)** · Built as a self-contained HTML/CSS/JS app (no backend required for the demo)

---

## ✨ Features

- **Live Price Board** — Browse today's prices by city and category, with real-time search and filtering.
- **Price Trend Charts** — Click any item to see a 7/14/30-day trend (avg / min / max) rendered as an inline SVG line chart.
- **Compare Mandis** — Look up any item and instantly rank all mandis in a city from cheapest to most expensive.
- **Price Alerts** — Set a target price for an item; get flagged when a vendor posts at or below it.
- **Vendor Dashboard** — Registered vendors can log in, publish/update daily prices, manage stock status, and see their own listings.
- **Vendor Registration & Auth** — Simple email/password signup and login flow for mandi vendors.

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript (no framework, no build step)
- **Charts:** Hand-rolled inline SVG rendering (no charting library dependency at runtime)
- **Persistence (demo):** `localStorage` for vendor session and alerts; in-memory generated dataset for prices
- **Icons:** [Lucide](https://lucide.dev/)

> Note: This is currently a **frontend-only demo** — vendor data, prices, and auth are simulated in-browser with generated sample data. See [Roadmap](#-roadmap) for backend plans.

## 📂 Project Structure

```
mandibhav/
└── index.html   # Entire app: markup, styles, and logic in one file
```

## 🚀 Getting Started

No build tools or dependencies required.

```bash
git clone https://github.com/deekshithagowda9865/mandibhav.git
cd mandibhav
open index.html   # or just double-click the file / use a Live Server extension
```

## 🖥️ Usage

1. **Browse prices** — Select a city, search or filter by category on the Price Board.
2. **View trends** — Click any price card to open its trend chart.
3. **Compare** — Go to the *Compare* tab, enter an item and city to rank all mandis by price.
4. **Set alerts** — Go to *Alerts*, enter your email, item, city, and target price.
5. **Vendor login** — Use a demo account (see below) or register a new mandi to publish prices from the *Dashboard*.

### Demo Vendor Login
| Email | Password |
|---|---|
| `ramesh@krmarket.com` | `password123` |
| `suresh@ymandi.com` | `password123` |
| `priya@jmandi.com` | `password123` |

## 🗺️ Roadmap

- [ ] Replace in-memory data with a real backend (Node/Express + MongoDB or PostgreSQL)
- [ ] Real authentication (hashed passwords, JWT sessions) instead of plaintext demo auth
- [ ] Persist alerts server-side and send actual email/SMS notifications
- [ ] Deploy live version (Vercel/Render) and add link above
- [ ] Add automated tests and CI (GitHub Actions)
- [ ] Mobile-responsive polish and PWA support

## ⚠️ Known Limitations (demo stage)

- Prices are randomly generated on each page load, not sourced from a real market feed.
- Passwords are stored in plaintext in demo data — **do not reuse real passwords**.
- Data resets on refresh except for vendor session and alerts (stored in `localStorage`).

## 🤝 Contributing

Issues and PRs are welcome. If you spot a bug or have an idea for a feature, feel free to open an issue.

## 📄 License

[MIT](LICENSE)


