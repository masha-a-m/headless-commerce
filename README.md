# Headless Commerce Store

A modern, headless e-commerce frontend built with vanilla JavaScript and Tailwind CSS, featuring a Shopify-inspired product catalog and Stripe-ready checkout flow. This demo showcases a complete cart management system with a sleek, responsive interface.

## ✨ Features

- **Headless Architecture** – API-first product data layer (mock Shopify GraphQL-style)
- **Shopping Cart** – Persistent cart with localStorage, quantity controls, and real-time updates
- **Stripe Integration** – Simulated payment intent flow with Stripe branding
- **Responsive Design** – Mobile-first layout using Tailwind CSS
- **Next.js Vibe** – Modern UI with smooth transitions, backdrop blur, and card hover effects
- **Product Grid** – 8 demo products with images, pricing, discount badges, and vendor info
- **Toast Notifications** – User feedback for cart actions

## 🚀 Quick Start

1. **Clone or download** the `index.html` file
2. **Open directly** in your browser (no build step required)
3. **Start shopping** – add items to cart, adjust quantities, and proceed to checkout

```bash
# Just open the file
open index.html
```

## 🛍️ Demo Workflow

1. Browse products displayed in a responsive grid
2. Click "Add to Cart" on any product
3. Open the cart sidebar (top-right bag icon)
4. Update quantities or remove items
5. Click "Checkout with Stripe" to simulate payment
6. Cart persists after page refresh

## 🧰 Tech Stack

| Technology | Purpose |
|------------|---------|
| Tailwind CSS | Utility-first styling |
| Vanilla JS | Cart logic, DOM manipulation, state management |
| Font Awesome | Icons (shopping bag, user, stripe, etc.) |
| Google Fonts (Inter) | Typography |
| Stripe JS SDK | Mock payment intent & branding |

## 📁 Project Structure

```
index.html          # Single-file application
├── Tailwind CDN    # CSS framework
├── Custom JS       # Cart, products, checkout simulation
└── Mock API        # 8 product objects (Shopify-like structure)
```

## 🧪 Mock Data

Products include:
- `id` (Shopify GID format)
- `title`, `vendor`, `price`, `compareAtPrice`
- `image` (Unsplash URLs)
- `availability`

## 💳 Stripe Simulation

The checkout button triggers a simulated payment intent:
- Calculates cart subtotal in cents
- Shows order summary dialog
- Clears cart on "success"
- No actual API keys required (test mode simulation)

## 🎨 Customization

### Modify Products
Edit the `PRODUCTS_API` array in the `<script>` section:

```javascript
const PRODUCTS_API = [
  { id: "...", title: "Your Product", price: 49.99, image: "URL", vendor: "Brand" },
  // ...
];
```

### Change Styling
Adjust Tailwind classes in the HTML or override with custom CSS.

### Enable Real Stripe
Replace the publishable key and implement a backend endpoint to create actual PaymentIntents.

## 📦 localStorage

Cart data is automatically saved to `localStorage` under the key `headless_cart`, preserving items between page reloads.

## 🌐 Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge) with ES6 support.

## 📄 License

MIT – free to use, modify, and distribute.

---

Built with ☕ and headless commerce vibes.