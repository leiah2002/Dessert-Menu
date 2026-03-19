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
- [Contributing](#
- [License](

---

## 📖 Description

Dessert Menu is a small but elegant web project that demonstrates modern HTML structuring techniques combined with Tailwind CSS. The project showcases how utility-first styling can create visually appealing, responsive layouts without the need for a separate stylesheet. Perfect for learning how Tailwind CSS works in a real-world context.

---

 ✨ Features

### Visuals (UI)
- Clean, modern dessert menu design
- Beautiful imagery with smooth visual presentation
- Consistent typography and spacing using Tailwind utility classes
- Elegant card-based layout for menu items

### Responsiveness (UX)
- Fully responsive design that adapts to all screen sizes
- Mobile-first approach using Tailwind's responsive prefixes
- Optimized layout for desktop, tablet, and mobile devices

### Functionality
- Fast loading with minimal dependencies
- Inline Tailwind styling for easy customization
- No build step required when using Tailwind CDN

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and semantic markup |
| Tailwind CSS | Utility-first styling framework |

---

## 📁 Project Structure

```
dessert-menu/
├── index.html      # Main HTML file with Tailwind styling
├── daisy.jpg       # Dessert image
└── README.md       # Project documentation
```

---

## ⚙️ Installation

### Option 1 — No Installation (CDN)
If you're using Tailwind via CDN, no installation is needed. Just open `index.html` in your browser.

Make sure your `index.html` has this in the `<head>`:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

Then simply double-click `index.html` to open it in your browser. Done! ✅


## 🚀 Usage

### Opening the Project
Simply open `index.html` in any modern browser:
- **Windows**: Double-click `index.html`
- **Mac**: Right-click → Open With → Browser

### Customizing Menu Items
To add a new dessert item, copy and paste a card block in `index.html`:
```html
<div class="bg-white rounded-lg shadow-md p-4">
  <img src="your-image.jpg" alt="Dessert Name" class="w-full rounded-md">
  <h2 class="text-xl font-bold mt-2">Dessert Name</h2>
  <p class="text-gray-500">Description of the dessert</p>
  <p class="text-pink-500 font-semibold mt-1">$5.99</p>
</div>
```

### Changing Colors
Tailwind makes color changes easy — just update the class:
```html
<!-- Change text color -->
<p class="text-pink-500">  →  <p class="text-purple-500">

<!-- Change background -->
<div class="bg-white">  →  <div class="bg-yellow-50">
```

---

## 🔧 Configuration

### Tailwind CDN (Quick Start)
Add this to your `<head>` tag for instant Tailwind:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

### Custom Colors
Extend Tailwind's theme in your config:
```js
theme: {
  extend: {
    colors: {
      dessert: {
        pink: '#FFB6C1',
        cream: '#FFFDD0',
      }
    }
  }
}
```

### Custom Fonts
Add Google Fonts and configure in Tailwind:
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display&display=swap" rel="stylesheet">
```
```js
theme: {
  extend: {
    fontFamily: {
      display: ['Playfair Display', 'serif'],
    }
  }
}
```

---

## 🔍 Troubleshooting

### Tailwind styles not showing
- Make sure the CDN script tag is in your `<head>` section
- Check that your internet connection is active (CDN requires internet)
- Try clearing your browser cache with **Ctrl + Shift + R**

### Image not displaying
- Check that `daisy.jpg` is in the same folder as `index.html`
- Verify the image path in your `src` attribute matches exactly
- File names are case-sensitive — `Daisy.jpg` ≠ `daisy.jpg`

### Layout looks broken on mobile
- Make sure you have the viewport meta tag in your `<head>`:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Commit: `git commit -m "Add your feature"`
5. Push: `git push origin feature/your-feature`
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

*Built with 🍰 using HTML & Tailwind CSS*# Dessert-Menu
