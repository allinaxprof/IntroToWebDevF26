# Final Proposal: IMBROKE (continued from midterm)

# Midterm site: https://allinaxprof.github.io/IntroWebDevF26-midterm/

# Midterm repo: https://github.com/allinaxprof/IntroWebDevF26-midterm

For the final I'm continuing my midterm fake shopping site, **IMBROKE**. Right now it looks finished, but it's all
static: every clothing item is hand-copied HTML on every page, the cart is three hard-coded items, and the "Add to Cart"
button does nothing. The final turns it into a working (fake) store, where you can add items, see your cart count
everywhere, and "spend" fake money.

## Where the midterm is now

- 11 category pages (`womens.html`, `mens-tops.html`, `sale.html`, etc.) that each have their own copy of product cards
- 21 product pages in `products/` that each have the product info typed out by hand
- `cart.html` with three fake items and a fixed total
- `js/main.js` only has the mobile menu toggle and the size picker
- No Bootstrap. All styling is my own CSS (`css/style.css`) with Google Fonts (Limelight, IBM Plex Serif,
  Londrina Sketch) and a purple/unicorn pastel color scheme

## Planned changes and additions

### 1. Clothing list in JavaScript

Instead of typing the products into every page, I'll keep **one array of product objects** in a JS file
(`js/products.js`). Each product will look something like:

```js
{
  id: "red-shirt",
  name: "Red Shirt",
  price: 19.99,
  salePrice: null,        // or a number if it's on sale
  gender: ["men"],        // "women", "men", or both
  piece: "tops",          // tops, bottoms, shoes
  style: ["casual"],      // casual, evening
  sizes: ["S", "M", "L", "XL"],
  image: "img/redshirtsmall.png",
  description: "A classic red short-sleeve shirt in soft cotton...",
  care: "Machine wash cold with like colors. Tumble dry low."
}
```

- Each category page will have an empty container, and JS will **filter** the array (e.g. women + tops, or anything
  with a `salePrice` for the sale page) and build the product cards from it
- Sale tags (old price crossed out, % off) get calculated from `price` and `salePrice` instead of typed in
- Replace the 21 product pages with **one** `product.html` that reads the product id from the URL
  (`product.html?id=red-shirt`) and fills in the image, name, price, sizes, description, and care instructions
- The navbar "NEW" dropdown images can come from the list too
- This touches every category page and every product page

### 2. Working cart with local storage

- "Add to Cart" on the product page saves the item (id, chosen size, quantity) to `localStorage`
- Adding the same item and size again increases the quantity instead of making a duplicate
- `cart.html` builds the cart from `localStorage` instead of the hard-coded items
- Buttons on the cart page to change quantity and remove items
- Total is calculated from the cart, not typed in
- Empty cart message when there's nothing in it

### 3. Cart count in the navbar

- A count bubble next to "My Cart" in the navbar on **every** page, showing the number of items in the cart
- Updates right away when you add something, without refreshing

### 4. Random color accents

- Pick random accent colors from a set of my y2k pastels on each page load and set them as CSS variables
  (`--accent-color`, etc.) with JavaScript
- Used across the site: borders, buttons, sale tags, navbar dropdowns, product image borders
- Colors will be picked from a list so they always look good with the main purple, instead of totally random hex codes

### 5. Fake wallet (stretch, if more is needed)

- The cart page gives you a random amount of fake money, saved in `localStorage` so it doesn't change on every refresh
- "Place Order" checks if you can afford it, subtracts the total from the wallet, and empties the cart
- If you can't afford it, show a joke message (keeping the site's "Really trying to spend your money, huh?" humor)
- Maybe a "Download More Money" button as a nod to the Download More RAM inspiration

## Other libraries

- Custom JS: the product list filtering, URL reading, cart, cart count, random colors, and wallet are all my own code
- External framework: try jQuery for building the product cards and updating the cart and cart count

## To do list

- [ ] Write `js/products.js` with all 21 products as objects
- [ ] Write a function that builds a product card from a product object
- [ ] Replace hard-coded cards on all 11 category pages with filtered lists
- [ ] Build the single `product.html` page that reads `?id=` from the URL
- [ ] Update all links (category pages, navbar dropdowns) to point to `product.html?id=...`
- [ ] Delete the old individual product pages
- [ ] Make the size picker save the chosen size
- [ ] "Add to Cart" saves to `localStorage` and shows an "Added to cart!" message
- [ ] Cart count bubble in the navbar on every page
- [ ] Rebuild `cart.html` from `localStorage` with quantity and remove buttons
- [ ] Calculate the cart total
- [ ] Random accent colors on page load
- [ ] (Stretch) Random wallet, "Place Order" subtracts from it, popup message for the result
- [ ] Test on phone size, especially the mobile menu with the new cart count

## New concepts to learn

- Arrays of objects and `filter()``
- Reading URL parameters (`URLSearchParams`)
