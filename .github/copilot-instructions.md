# ShareCart Project Guidelines

**ShareCart** — A B2B Surplus Marketplace for Reducing Food Waste

## Project Overview
A college project web application connecting vendors (grocery stores, bakeries, farmers) to buy/sell surplus food nearing expiry at discounted prices, reducing food waste and improving supply chain efficiency.

## Technical Stack
- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Architecture**: Component-based, responsive design (mobile-first)
- **No frameworks**: Vanilla JS, Flexbox/Grid layouts
- **Styling approach**: BEM methodology with CSS variables for theming

## Colors & Design System
- **Primary**: Purple gradient (#7c3aed to #c084fc)
- **Secondary**: Teal/Green (#14b8a6 for actions)
- **Background**: Light pastel (#f8f5fc or #fafafa)
- **Alerts**: Red (#ef4444 expiring), Green (#10b981 safe)
- **Text**: Dark gray (#1f2937 - #374151)
- **Font**: Inter or Poppins (sans-serif)

## Pages Implemented
1. **Login** — Phone, shop name, location, category
2. **Dashboard** — Search, categories, sellers, nearby items
3. **Product Detail** — Info, ratings, location, negotiate/buy buttons
4. **Create Listing** — Category, product, quantity, expiry date
5. **Chat** — Message bubbles, empty state
6. **Profile** — User info, settings, logout

## Navigation
- Bottom navigation bar (mobile-optimized)
- Icons: Home, My Products, Chat, Create, Profile
- Smooth page transitions

## Code Organization
```
index.html           # Single-page app with all pages
styles.css          # All styling with CSS variables
app.js              # Navigation, modals, form validation
```

## Key UX Features
- Smooth hover effects and transitions
- Card-based layout with shadows and rounded corners
- Interactive button feedback
- Color-coded expiry indicators
- Toast notifications (optional enhancements)
- Modal dialogs for product details
- Form validation with visual feedback

## Development Guidelines
- Keep JavaScript functions small and reusable
- Use semantic HTML elements
- Organize CSS by page/component
- Comment complex logic
- Test on mobile (375px) and desktop (1360px+)
- Responsive breakpoints: 640px, 768px, 1024px
