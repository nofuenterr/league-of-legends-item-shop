# Summoner's Shop

> A League of Legends-inspired e-commerce shop — browse and buy in-game items using real game data.

![Preview](public/Desktop.png)

**Live Demo:** [summoners-shop.vercel.app](https://summoners-shop.vercel.app)

---

## Overview

Summoner's Shop is a themed e-commerce experience inspired by Riot Games' League of Legends. Products are based on actual in-game items pulled from Riot's Data Dragon API. Users can browse, filter, sort, and add items to a cart — with game-accurate pricing in gold, random stock levels, and occasional discounts.

---

## Features

- Browse in-game items with tags, costs, and descriptions
- Filter by search query, item tags, and gold price range
- Sort alphabetically (A–Z, Z–A) or by gold (high to low, low to high)
- Active filter chips that can be removed individually
- Add, increment, decrement, and remove items in the cart
- Random stock and discount system per item
- CTA shortcuts to shop from the Home and Cart pages

---

## Tech Stack

| Category | Technology |
|---|---|
| Framework | React + Vite |
| Language | JavaScript |
| Styling | CSS Modules |
| Routing | React Router |
| Data | Riot Data Dragon API |

---

## Getting Started

### Prerequisites

- Node.js `v18+`

### Installation

```bash
git clone https://github.com/nofuenterr/league-of-legends-item-shop.git
cd league-of-legends-item-shop
npm install
```

### Running the App

```bash
npm run preview
```

### Build

```bash
npm run build
```

---

## Screenshots

| Desktop | Tablet | Mobile |
|---|---|---|
| ![Desktop](public/Desktop.png) | ![Tablet](public/Tablet.png) | ![Mobile](public/Mobile.png) |

---

## To-do

### In Progress / Upcoming

- [ ] Filter by favorites
- [ ] Filter by recommended
- [ ] Sort by recommended
- [ ] Layout toggle (Gallery / List view)
- [ ] Favorites feature
- [ ] Shipping feature
- [ ] Profile feature (gold, inventory, stats)
- [ ] Owned gold display
- [ ] Inventory (checked out items)
- [ ] Selling feature
- [ ] Item stat display
- [ ] Total stats aggregation
- [ ] Farm gold feature

### Completed

- [x] Cart item quantity controls (increment, decrement, input)
- [x] CTA to shop from Home and Cart
- [x] Item tags display
- [x] Filter by search, tags, and gold
- [x] Removable active filter chips
- [x] Sort alphabetically and by gold
- [x] Stock system (randomized per item)
- [x] Discount system

---

## Credits

This project is for personal/portfolio use. I do not own any rights to League of Legends assets or intellectual property. All rights belong to Riot Games.

- Item images sourced from [League of Items](https://leagueofitems.com/)
- Product data from [Riot Data Dragon](https://developer.riotgames.com/docs/lol)

---

*Developed by **RR Nofuente***