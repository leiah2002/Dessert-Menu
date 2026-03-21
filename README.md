# 🍰 Dessert Menu

A modern, beautifully styled dessert menu built with clean HTML structure and Tailwind CSS — a utility-first CSS framework that allows you to style elements directly within your HTML tags, without writing a single line of custom CSS.

---

## 📋 Table of Contents

- [Description]
- [Features]
- [Technologies Used]
- [Project Structure]
- [Installation]
- [Usage]
- [Configuration]
- [Troubleshooting]
- [Contributing]
- [License]

---

## 📖 Description

Dessert Menu is a small but elegant web project that demonstrates modern HTML structuring techniques combined with Tailwind CSS. The project showcases how utility-first styling can create visually appealing, responsive layouts without the need for a separate stylesheet. Customers can browse desserts, add them to a cart, and place orders with a confirmation message.

---

## ✨ Features

### Visuals (UI)
- Clean, modern dessert menu design
- Beautiful gradient header from pink to purple
- Elegant card-based layout for menu items
- Slide-out cart sidebar with smooth animation
- Order confirmation popup modal

### Responsiveness (UX)
- Fully responsive design that adapts to all screen sizes
- Mobile-first approach using Tailwind's responsive prefixes
- Optimized layout for desktop, tablet, and mobile devices

### Functionality
- Add to Cart button on each dessert card
- Live cart item count badge on the cart button
- Slide-out cart sidebar showing items, quantities and total
- Remove items from cart
- Checkout with customer name and order confirmation message
- No backend required — runs entirely in the browser

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and semantic markup |
| Tailwind CSS | Utility-first styling framework |
| JavaScript | Cart logic and interactivity |

---

## 📁 Project Structure

```
dessert-menu/
├── index.html      # Main HTML file with Tailwind styling and cart logic
├── daisy.jpg       # Dessert image
└── README.md       # Project documentation
```

---

## ⚙️ Installation

### No Installation Needed!
This project uses Tailwind CSS via CDN — just open `index.html` in your browser.

Make sure your `index.html` has this in the `<head>`:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

Then simply double-click `index.html` to open it in your browser. Done! ✅

---

## 🚀 Usage

### Opening the Project
Double-click `index.html` to open it in any modern browser.

### Adding Items to Cart
- Click **Order Now** on the dessert card to add it to your cart
- The cart button in the header shows a live count of items
- Click the cart button to open the slide-out sidebar

### Placing an Order
1. Add dessert to your cart
2. Click **Checkout** in the cart sidebar
3. Enter your name when prompted
4. A confirmation message will appear

### Adding More Dessert Cards
Copy and paste this card block inside the grid in `index.html`:
```html
<div class="bg-white rounded-xl shadow-lg overflow-hidden">
  <img src="your-image.jpg" class="w-full h-48 object-cover">
  <div class="p-6">
    <h3 class="text-xl font-bold mb-2">Dessert Name</h3>
    <p class="text-gray-600 text-sm mb-4">Description here.</p>
    <div class="flex items-center justify-between">
      <span class="text-2xl font-bold text-purple-600">Ksh 500</span>
      <button onclick="addToCart('Dessert Name', 500)" class="bg-purple-600 text-white px-4 py-2 rounded-lg hover:bg-purple-700">
        Order Now
      </button>
    </div>
  </div>
</div>
```

---

## 🔧 Configuration

### Changing Colors
Update Tailwind classes directly in the HTML:
```html

<button class="bg-purple-600">  →  <button class="bg-pink-600">

<header class="from-pink-500 to-purple-600">  →  <header class="from-orange-400 to-red-500">
```

### Changing Prices
Update the price in both the display and the `addToCart()` call:
```html
<span class="text-2xl font-bold text-purple-600">Ksh 900</span>
<button onclick="addToCart('Dessert Name', 900)">Order Now</button>
```

---

## 🔍 Troubleshooting

### Tailwind styles not showing
- Make sure the CDN script tag is in your `<head>` section
- Check your internet connection is active
- Clear browser cache with **Ctrl + Shift + R**

### Cart button not working
- Make sure the `<script>` block is inside your `<body>` before `</body>`
- Check that the `onclick` on your button matches the function name exactly: `addToCart()`

### Image not displaying
- Check that `daisy.jpg` is in the same folder as `index.html`
- File names are case-sensitive — `Daisy.jpg` ≠ `daisy.jpg`

### Cart sidebar not sliding out
- Make sure `translate-x-full` class is on the cart sidebar div
- Check that Tailwind CDN is loaded correctly

### Layout looks broken on mobile
- Make sure you have this in your `<head>`:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the repository
2. Create a new branch: 
3. Make your changes
4. Commit: 
5. Push: 
6. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

```
MIT License

Copyright (c) 2026 Dessert Menu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software.
```

---

*Built with 🍰 using HTML, Tailwind CSS & JavaScript*
