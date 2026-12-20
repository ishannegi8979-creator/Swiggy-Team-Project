# Swiggy — AI Taste Bar Super-App (Frontend Concept)

A polished, responsive, **frontend-only Swiggy-inspired super-app** combining **Food Delivery**, **Instamart (Quick Grocery Commerce)**, and **Dineout (In-Place Table Booking)** with a **Personalized Taste Bar**, **multiple member profiles**, an interactive **10-question taste onboarding quiz**, and a live **Allergy & Dietary Guard**.

> **Disclaimer:** This is an independent educational/concept project inspired by Swiggy and is **not** officially affiliated with Swiggy. All data (profiles, carts, orders, bookings, reviews, and allergies) is stored locally in the browser using `localStorage`. No backend server or payment gateway is required.

---

## ✨ Key Features

### 1. Opening Splash Screen & Dynamic Section Themes
- **Swiggy Splash Screen:** Animated Swiggy Orange opening screen with pin logo, smooth auto-transition, and tap-to-skip.
- **Swiggy Home & Food:** Classic Swiggy Orange (`#FC8019`) with crisp white and charcoal (`#282C3F`) surfaces.
- **Instamart:** Automatically shifts to a vibrant **electric royal blue (`#0052FF`)** theme matching Instamart's mobile visual identity.
- **Dineout:** Automatically switches to a sleek **luxury dark theme (`#0B0814` / `#9D7CFF`)**.
- **3-Way Theme Switcher:** Toggle between **Light**, **Dark**, and **System Default** (syncs live with your device's OS theme).

### 2. Signature Taste Bar & AI Recommendation Engine
- Live multi-segment **Taste Archetype Bar** featured on the Home screen and in the **Taste Bar** tab (*Spice Chaser, Comfort Carb Lover, Sweet Tooth, Healthy Explorer, Street Food Soul*).
- Calculates personalized compatibility scores (**Taste %**, **Spice %**, **Cuisine %**, and **Overall Match**), clearly separated from crowd star ratings.
- Preserves the **5-level verdict system**:
  1. `Not worth it`
  2. `Meh`
  3. `Can try`
  4. `Definitely taste once`
  5. `Loved it`
- Rating past food orders with **1–5 stars** and **verdicts** dynamically recalibrates the Taste Bar.

### 3. Multiple Members & 10-Question Taste Onboarding
- Dedicated **`+ Add Member`** section in both desktop and mobile navigation bars.
- Create unlimited profiles with custom **Name, Relationship, Avatar Emoji,** and **Profile Color**.
- Launching a new member automatically opens the interactive **10-question Taste Quiz** covering cuisines, spice level, flavour profile, texture, diet type, favourite dishes, food style, adventurousness, budget per meal, dislikes, and **separate allergies**.
- Every member has **100% isolated** taste scores, carts, order history, table bookings, reviews, and allergies.

### 4. Working Allergy & Dietary Guard
- Smart keyword/alias matching across item names, descriptions, tags, and badges (`dairy`/`milk`/`paneer`/`cheese`, `gluten`/`wheat`/`naan`/`bread`, `peanuts`/`nuts`/`almond`/`cashew`, `egg`, `soy`, `seafood`, `sugar`, `garlic`, `onion`, or custom ingredients).
- Displays red **`⚠️ Allergy Alert`** warnings and lowers compatibility scores automatically.
- Includes an **Allergy Safe** filter chip in **Food** and **Instamart**, plus a quick Allergy manager in the **Taste Bar** tab.

### 5. Three Dedicated Services
- **Food Delivery:** Search, cuisine tiles, Pure Veg / Allergy Safe / Rating 4.5+ / Fast / Taste Match filters, detailed restaurant menus, and a dish customization modal (portion, spice, add-ons, cooking instructions, quantity).
- **Instamart (True Grocery-Only Catalog):** **41 packaged groceries & fresh farm picks** (zero cooked restaurant food!) with clickable category grids:
  - *Grocery & Kitchen:* Fruits & Veggies, Atta/Rice & Dal, Oil/Ghee & Masala, Dairy/Bread & Eggs
  - *Snacks & Drinks:* Cold Drinks & Juices, Ice Creams & Kulfi, Chips & Namkeens, Chocolates & Cakes, Tea/Coffee & Milk, Sauces & Spreads, Noodles & Pasta (dry packaged), Dry Fruits & Seeds
  - *Beauty, Wellness & Household:* Bath/Skin & Care, Cleaners & Home, Pet Supplies
  - Includes a **Price Drop Alert** carousel, MRP savings, health badges (`No Added Sugar`, `No Maida`, `No Palm Oil`, `No Trans Fat`), and honest `14–22 min` ETA estimates.
- **Dineout (In-Place Dine-In):** Vibe filters (*Rooftop, Date Night, Family, Live Music, Cafe, Fine Dining*), seating options, valet/live ambience amenities, local demo Lunch/Dinner table booking, booking history, cancellation, and a **Dineout Bill Calculator**.

### 6. Service-Specific Live Order Tracking
- **Food Delivery:** `Order placed` → **`Restaurant accepted`** → `Food preparation` → `Pickup` → `Delivery partner on the way` → `Delivered`.
- **Instamart:** `Order placed` → **`Dark store accepted`** → **`Packing your groceries`** → **`Ready for pickup`** → `Delivery partner on the way` → `Delivered`.
- Animated SVG delivery route map and printable invoice summary.

### 7. Cart, Coupons & Demo Checkout (No Payment Gateway)
- Automatic bill breakdown: item total, MRP savings, delivery fee, platform fee, packaging charge, GST (5% food + 18% fees), and coupon savings (`PALETTE50`, `TASTE20`, `INSTA30`, `FRESH15`).
- Instant demo order confirmation with **zero payment gateway integration**.

---

## 🚀 How to Run

No installation, build step, database, or server is required:

1. Download or clone the repository.
2. Open **`index.html`** in any modern browser (Chrome, Edge, Safari, Firefox).
3. Switch profiles, add members, take the 10-question Taste Quiz, test Allergy Guard, and explore Food, Instamart, and Dineout!

---

## 🛠 Tech Stack

- **Frontend:** HTML5, CSS3 (Custom Properties + GPU-accelerated animations), Vanilla JavaScript (ES6+)
- **Typography:** Plus Jakarta Sans & Fraunces (Google Fonts)
- **Persistence:** Browser `localStorage` (per-profile isolated state)
- **Themes:** Swiggy Orange (`#FC8019`), Instamart Blue (`#0052FF`), Dineout Dark (`#0B0814` / `#9D7CFF`), Light / Dark / System Default

---

## 📁 Project Structure

```text
├── index.html                  # Complete standalone frontend application
├── README.md                   # Project documentation
└── legacy/
    └── swiggy-original.html    # Original starting prototype
```

---

## 📝 Future Enhancements (Optional)
- Connect a Node.js/Express + PostgreSQL backend for multi-device sync and authentication.
- Integrate authorized restaurant, grocery, and reservation APIs (e.g., official Swiggy MCP endpoints: `https://mcp.swiggy.com/food`, `/im`, `/dineout`).
- Add live GPS maps for real-time delivery tracking.