# 🪔 DesiBazaar — Indian Grocery Store Website

A modern, interactive, culturally inspired Indian grocery store frontend built with **semantic HTML5, modern CSS3, and vanilla JavaScript**.

DesiBazaar combines a premium Indian visual identity with e-commerce interactions such as product filtering, cart management, pincode validation, delivery tracking, recipe shopping, regional discovery, grocery-basket building, and interactive food experiences.

> **Frontend-only project** — no React, Tailwind, backend, database, or external framework is required.

---

## ✨ Project Highlights

DesiBazaar is designed to feel like a real modern Indian grocery marketplace while maintaining a strong cultural identity.

### 🛍️ Core Shopping Experience

- Responsive e-commerce homepage
- Sticky glassmorphism navigation bar
- Product search and category filtering
- Product cards with:
  - Discount badges
  - Ratings
  - Organic labels
  - Veg indicators
  - Quantity controls
  - Add-to-cart interactions
- Slide-over shopping cart
- Live cart quantity and subtotal calculations
- Smart cart preview
- Smart product recommendations
- Free-delivery progress indicator
- Wishlist and account UI elements
- WhatsApp floating support button

### 🇮🇳 Indian Cultural Experiences

- Shop by Indian region
- Interactive "Explore India Through Food"
- "What Are You Cooking Today?" discovery section
- "Build Your Desi Thali" interactive experience
- "Build Your Grocery Basket" experience
- Interactive "Desi Bazaar Street"
- Dadi's Recipe Corner
- Dadi-style kitchen wisdom
- Pooja & spiritual essentials
- Festive deals and Indian celebration content
- Farmer storytelling and sourcing journey

### 🚚 Delivery Experience

- Pincode validation mock
- Quick Delivery section
- Delivery availability feedback
- Live Delivery Experience UI
- Animated order progress states
- ETA and distance display
- Express and family-grocery delivery modes
- Free delivery messaging above ₹999

### 🎨 Visual & Motion Design

- Warm Indian color palette
- Saffron, cardamom green, turmeric gold, terracotta, cream
- Serif + sans-serif typography pairing
- Indian-inspired cards and decorative elements
- Scroll reveal animations
- Hover lift effects
- Product image zoom
- Animated buttons and badges
- Floating elements
- Delivery route animation
- Interactive food and regional experiences
- Responsive mobile/tablet/desktop layouts

---

## 🧰 Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Layout, responsive design, animations, visual styling |
| Vanilla JavaScript | Interactions and application logic |
| CSS Grid | Product grids and section layouts |
| Flexbox | Navigation, cards, controls, responsive layouts |
| IntersectionObserver | Scroll reveal / animation triggers |
| localStorage | Client-side cart/wishlist-style persistence where applicable |

### No Frameworks

This project intentionally avoids:

- React
- Vue
- Angular
- Tailwind CSS
- Bootstrap
- jQuery

The goal is to demonstrate what can be achieved with modern native web technologies.

---

## 📁 Project Structure

The current project is intentionally kept simple for easy testing:

```text
DesiBazaar/
│
├── index.html
└── README.md
```

The `index.html` contains:

```text
├── HTML
├── CSS
└── JavaScript
```

all in one file for easy deployment and experimentation.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/desibazaar.git
cd desibazaar
```

### 2. Open the website

The project can run without a build step.

Simply open:

```text
index.html
```

in a modern browser.

### Recommended option

For a smoother development experience, use VS Code with the **Live Server** extension.

Then open:

```text
http://127.0.0.1:5500/
```

---

## 🖥️ Main Website Sections

The homepage contains a large multi-section experience.

### 1. Utility Bar

Includes:

- Free delivery message
- Currency
- Language option
- Support information

### 2. Sticky Navigation

Includes:

- DesiBazaar branding
- Search interface
- Category navigation
- Wishlist
- Profile
- Cart
- Dynamic cart counter

The navigation becomes a compact glassmorphism header while scrolling.

### 3. Hero Section

Contains:

- Large Indian grocery imagery
- Promotional messaging
- Primary CTAs
- Pincode delivery checker
- Hero/carousel interactions

### 4. Quick Delivery

Shows the journey:

```text
Pincode
   ↓
Basket
   ↓
Fresh Picking
   ↓
Packing
   ↓
Delivery
```

### 5. Today's Essentials

Fast-access grocery products for everyday shopping.

### 6. Shop by Region

Regional collections such as:

- Punjab
- South India
- Gujarat
- Bengal

### 7. What Are You Cooking Today?

Users can discover grocery combinations based on food intent rather than individual products.

Examples include:

- Punjabi Dinner
- South Indian Breakfast
- Evening Chai
- Street Food
- Bengali Feast
- Pooja Preparation

### 8. Bestsellers & Daily Essentials

Interactive product catalogue with:

- Pricing
- Ratings
- Discount badges
- Quantity controls
- Cart actions

### 9. Build Your Desi Thali

A signature interactive experience where users select a regional cuisine and build a traditional Indian thali.

Supported regional themes include:

- Punjab
- Gujarat
- South India
- Bengal
- Rajasthan

The section dynamically changes:

- Dishes
- Ingredients
- Item count
- Estimated value
- Dadi's recommendation

### 10. Build Your Grocery Basket

Users can choose predefined grocery baskets such as:

- Monthly Family Basket
- Indian Essentials
- Healthy Family Basket
- Student Starter

The basket updates dynamically with products and estimated total value.

### 11. Deals of the Day

Includes:

- Discount cards
- Countdown timer
- Progress / claimed indicators
- Quick add-to-cart actions

### 12. Explore India Through Food

A region-driven food discovery experience that highlights ingredients and flavours from different parts of India.

### 13. Desi Bazaar Street

An interactive marketplace concept with sections such as:

- Spice Shop
- Mithai House
- Chai Corner
- Grain Store
- Pickle House
- Pooja Store

### 14. Pooja & Spiritual Essentials

Includes festive and spiritual products such as:

- Agarbatti
- Camphor
- Kumkum
- Diya oil
- Pooja thalis

### 15. Festive Deals

A themed promotional section with:

- Sale messaging
- Countdown
- Festive styling
- Promotional CTA

### 16. Dadi's Recipe Corner

Recipes can simulate shopping by adding required ingredients directly to the cart.

### 17. Meet the Farmer

Brand-storytelling section that communicates:

```text
Farm
  ↓
Harvest
  ↓
Quality Check
  ↓
Packaging
  ↓
Kitchen
```

This helps communicate trust, sourcing, and authenticity.

### 18. Live Delivery Experience

Frontend delivery-tracking simulation with:

- Order status
- ETA
- Distance
- Progress percentage
- Animated route
- Delivery vehicle indicator

### 19. Smart Cart Preview

When a product is added:

- Mini cart preview appears
- Cart total updates
- Item count updates
- Free-delivery progress changes
- Free-delivery unlock state is shown when applicable

### 20. Smart Recommendations

Product recommendations dynamically react to shopping behavior and suggest complementary items.

Example:

```text
Basmati Rice
→ Dal
→ Ghee
→ Garam Masala
→ Pickle
```

### 21. Trust & Testimonials

Includes:

- Farmer sourcing
- Quality claims
- Delivery messaging
- Customer testimonials
- Verified-buyer UI

### 22. Newsletter

Newsletter signup component with frontend validation.

### 23. Footer

Includes:

- Brand story
- Quick links
- Payment methods
- Support details
- Copyright
- Social-style navigation

---

## 🎨 Design System

### Primary Colors

```css
--saffron: #E86A17;
--green: #2C5E3B;
--gold: #F4A261;
--terracotta: #A04026;
--cream: #FFFDF9;
--charcoal: #1C1917;
```

### Design Direction

The visual language combines:

- Indian heritage
- Premium grocery retail
- Warm hospitality
- Modern e-commerce
- Editorial food photography
- Subtle festive details

The goal is to avoid looking like a generic grocery template.

---

## 📱 Responsive Design

The website is designed for:

- 📱 Mobile phones
- 📲 Tablets
- 💻 Laptops
- 🖥️ Desktop monitors

Responsive techniques include:

- CSS Grid
- Flexbox
- Fluid spacing
- Breakpoint-based layout changes
- Mobile navigation adjustments
- Responsive cards
- Touch-friendly buttons
- Mobile-friendly sticky navigation
- Horizontal scrolling collections where appropriate

---

## ⚙️ Frontend Functionality

### Cart

The cart supports:

- Add item
- Remove item
- Increase quantity
- Decrease quantity
- Live subtotal
- Item count
- Delivery progress
- Bundle/basket additions

### Pincode Checker

A lightweight frontend validation mock checks whether the entered pincode:

- Contains 6 digits
- Is formatted correctly
- Can display a success/error message

> This is a frontend demo only and does not contact a real delivery API.

### Product Filtering

Products can be filtered by categories such as:

```text
All
Spices
Staples
Snacks
```

### Countdown

Festive/deal timers are handled with JavaScript and update in the browser.

### Scroll Animations

`IntersectionObserver` is used for reveal effects without requiring a third-party animation library.

---

## 🌐 Images & External Assets

The design uses web-hosted imagery for realistic Indian grocery visuals.

Typical image themes include:

- Indian spices
- Basmati rice
- Indian sweets
- Chai
- Ghee
- Samosa
- Indian markets
- Rangoli
- Farmers and farms

Because these images are fetched remotely, network availability may affect loading.

For production use, replacing external imagery with locally hosted optimized assets is recommended.

---

## 🧪 Testing

Before pushing changes, check the project in:

- Chrome
- Edge
- Firefox
- Safari
- Mobile Chrome
- Mobile Safari

Also test:

- Sticky navigation
- Cart drawer
- Product filtering
- Pincode validation
- Quantity controls
- Delivery interactions
- Thali selection
- Grocery basket selection
- Smart cart
- Recommendation actions
- Mobile layouts

---

## 🔐 Important Note

This repository is a **frontend prototype**.

It does not currently include:

- Real authentication
- Real payment processing
- Real order management
- Real inventory
- Real delivery APIs
- Real customer database
- Real backend services
- Real-time order tracking
- Production security controls

Any delivery, cart, payment, pincode, or account behavior should be considered a UI/demo implementation unless connected to real APIs.

---

## 🚧 Future Roadmap

Potential next features:

- [ ] Product detail pages
- [ ] Full shop/category pages
- [ ] Checkout experience
- [ ] User account dashboard
- [ ] Wishlist persistence
- [ ] Real backend API
- [ ] Authentication
- [ ] Payment gateway
- [ ] Real delivery availability API
- [ ] Real order tracking
- [ ] Product reviews
- [ ] Loyalty / Desi Rewards
- [ ] Gift-box builder
- [ ] AI grocery assistant
- [ ] Personalized recommendations
- [ ] Inventory availability
- [ ] CMS/admin dashboard
- [ ] Image optimization/CDN pipeline
- [ ] PWA support
- [ ] SEO optimization
- [ ] Analytics

---

## 💡 Project Philosophy

DesiBazaar is designed around one simple idea:

> **Give the user the problem, and make discovering the ingredients, building the basket, and getting the food home feel effortless.**

The interface intentionally combines:

**Indian culture + modern e-commerce + interaction + storytelling**

rather than relying only on standard grocery-store UI patterns.

---

## 🤝 Contributing

Contributions, ideas, design improvements, and frontend experiments are welcome.

A good contribution should:

1. Maintain responsive behavior.
2. Preserve accessibility and semantic HTML.
3. Avoid unnecessary dependencies.
4. Match the existing DesiBazaar visual system.
5. Keep interactions lightweight and performant.

---

## 📄 License

Choose a license appropriate for your project before publishing commercially.

For example, if you want a permissive open-source license, you can add an `MIT License` file to the repository.

---

## 👨‍💻 Author

**DesiBazaar**

Modern Indian grocery e-commerce frontend concept.

Built with ❤️ using HTML, CSS & Vanilla JavaScript.

---

### ⭐ If you like the project

Give the repository a star and consider sharing it with other frontend developers interested in building rich, culturally inspired web experiences.
