# Gadget Store — Mobile E-commerce UI

A mobile-first, standalone HTML/CSS/JavaScript recreation of the nine reference screenshots:
1. Animated splash screen
2. Login / create account
3. Home / promotional hero
4. Shop with categories and live search
5. Shopping bag with adjustable quantities
6. Checkout with address and payment selection
7. Order confirmation
8. Order history and tracking timeline
9. Account

## Run
Open `index.html` in a browser, or use the VS Code Live Server extension.
No installation and no backend are required.

## Demo information
The login form accepts any valid email and a password of 4+ characters. Guest access works. This is a **UI demo**, not secure authentication.
The cart, orders, and profile are saved in your browser's `localStorage`. Checkout does **not** process real payments; selection is illustrative. The mobile layout is 360px max on desktop, full width on smaller mobile screens.

## Files
- `index.html`: markup and self-contained SVG icons
- `styles.css`: responsive styles for all screens
- `app.js`: UI navigation and demo interactions
- `assets/`: cropped product/hero images from the supplied screenshots (upscaled for display)

## Notes
The screenshots are small (approximately 170px wide); exact pixel-level reproduction on modern phone sizes is inherently approximate. The included crops match the reference artwork but can look soft at full display size. Replace them with original high-resolution product photography for production. Backend integration (Supabase, real authentication, and actual checkout) is not included.
