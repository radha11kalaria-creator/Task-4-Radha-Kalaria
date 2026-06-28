# ⚡ UI/UX Design — Project 4: The Living Prototype

> **"Delivering Health at the Speed of Life"**
> Green Grocer App — Interaction Design & Prototyping
> Batch 2026 | Powered by DecodeLabs

---

## 🚀 Project Overview

Project 4 is the **motion phase** of the UI/UX Design Industrial Training at DecodeLabs. Moving beyond static screens, this project is about breathing life into designs through interactions, transitions, and micro-animations — turning a design file into a **fully clickable, feel-real prototype**.

The project is built around the **Green Grocer App** — a fast grocery delivery app with a 15-minute delivery promise, focused on fresh produce and a seamless shopping experience.

---

## 🎯 Mission

> *"Your design is ready, but stakeholders can't 'feel' how it works. They want to see the transitions, button clicks, and the overall flow before it goes to developers."*

| Goal | Description |
|------|-------------|
| Connect all screens | Link all 3+ screens using Figma prototype connections |
| Add micro-interactions | Button hover effects, loading states, smooth transitions |
| Deliver a living prototype | A shareable clickable link that looks and acts like a real app |

---

## 📱 App: Green Grocer

**Tagline:** *Delivering Health at the Speed of Life*

A mobile grocery delivery app featuring:
- 15-minute delivery promise
- Fresh produce browsing (Tomatoes, Carrots, Avocados, Berries, Greens)
- Product detail pages with ratings and checkout flow
- Guest checkout for frictionless conversion

---

## 🗺️ User Flow — The Happy Path

The core user journey optimized for maximum conversion efficiency:

```
Homepage
   │
   │  Browse fresh produce
   ▼
Search
   │
   │  Find item, tap product
   ▼
Add to Cart  ──────── (Out of Stock? → Error State)
   │
   │  Review cart items
   ▼
Checkout ────────────  (Payment Error? → Error State)
   │                   (Invalid Address? → Error State)
   │  Place Order
   ▼
Order Confirmed ✅
"Thank You! Your order is on the way."
```

---

## 🧠 Key Design Concepts Covered

### 1. Engineering the Dopamine Loop
Building trust through immediate system response — every interaction follows the cycle:

```
Trigger → Rules → Feedback → Loop
  (tap)   (action)  (confirm)  (repeat)
```
The "Add" button glows on press, a loader spins briefly, then turns green with a checkmark — rewarding the user instantly.

### 2. The Happy Path Strategy
Optimizing the "Sunny Day Scenario" for conversion — designing the ideal user journey first, then handling edge cases (Login Failed, Out of Stock, Payment Error, Returns) as secondary flows.

### 3. Designing for the One-Handed User
All primary CTAs and interactive elements placed within the **thumb zone** (bottom 60% of screen). Accessibility standard: **44pt minimum touch targets** throughout.

### 4. The Figma Prototyping Toolkit
Three core Figma features used to build the prototype:
- **Smart Animate** — smooth transitions between screens (Ease Out, 300ms)
- **Interactive Components** — button states (Default → Hover → Pressed → Disabled) built into component sets
- **Overlays** — modals and bottom sheets without extra screens

### 5. Native-Feel Carousel
A swipeable horizontal carousel built using:
- Figma Auto Layout (16px gap, Kale Green `#2E7D32`)
- Drag trigger with Smart Animate (Ease Out, 300ms)
- Color accent: Tomato Red `#D32F2F`

### 6. Frictionless Conversion — Cart → Payment → Success
Speed over data collection:

```
Your Cart  →  Payment (auto-fill)  →  Order Placed ✅
```
Guest checkout enabled — no forced account creation.

---

## ✅ UX Audit Checklist

| Criteria | Status |
|----------|--------|
| No dead ends | ✅ Every screen has a back/exit path |
| Consistent gestures | ✅ Swipe, tap, drag all behave predictably |
| Clear value proposition | ✅ "15 min delivery" visible on first screen |
| System feedback | ✅ Every action has a visual response |

---

## 🛠️ Tools & Tech

| Tool | Usage |
|------|-------|
| **Figma** | UI Design + Prototype Mode |
| **Smart Animate** | Screen transitions (Ease Out, 300ms) |
| **Interactive Components** | Button states, toggles |
| **Auto Layout** | Carousel, grid, responsive spacing |
| **Canva** | Presentation deck (this document) |

---

## 🎨 Design Tokens

| Token | Value | Usage |
|-------|-------|-------|
| Kale Green | `#2E7D32` | Primary CTA, highlights |
| Tomato Red | `#D32F2F` | Swipe interactions, accents |
| Warm Orange | `#F57C00` | Buttons, badges, price tags |
| Off-white | `#FAFAF7` | Background, cards |

---

## 📂 Prototype Screens

```
Green Grocer App/
├── Homepage          → Hero banner, product grid, search bar
├── Search            → Keyboard, live results
├── Product Detail    → Image, rating, quantity, checkout CTA
├── Cart              → Item list, guest checkout button
├── Payment           → Auto-fill card, Place Order
└── Order Confirmed   → Thank You screen, order tracking
```

---

## 👤 About

**Program:** UI/UX Design Industrial Training
**Project:** Project 4 — The Living Prototype
**Batch:** 2026
**Organization:** DecodeLabs
**Location:** Greater Lucknow, India
**Website:** [www.decodelabs.tech](http://www.decodelabs.tech)
**Contact:** decodelabs.tech@gmail.com

---

**Designer:** Radha
**Tool:** Figma (Prototype Mode)

---

> *"Before you hand off to developers, you must master the pulse of the user journey through transitions and button clicks."* ⚡
