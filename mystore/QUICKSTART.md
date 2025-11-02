# MyStore - Quick Start Guide

## 🚀 Get Started in 3 Steps

### 1. Navigate to Project
```bash
cd mystore
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Run Development Server
```bash
npm run dev
```

Then open your browser to `http://localhost:5173`

---

## 📋 Common Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install all dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |

---

## 🎯 What You'll See

### Home Page (/)
- Hero banner with call-to-action
- Trending products section (6 items)
- All products grid with search and filter
- Features section

### Product Detail (/product/:id)
- Image gallery with thumbnails
- Size and color selection
- Quantity picker
- Add to Cart & Buy Now buttons
- Product information

### Cart (/cart)
- List of cart items
- Quantity controls
- Remove items
- Total price calculation
- Checkout button

### Contact (/contact)
- Contact form with validation
- Business information
- Google Maps embed

---

## 🛒 Features to Try

1. **Search Products**: Use the search bar on the home page
2. **Filter by Category**: Select a category from the dropdown
3. **Add to Cart**: Click "Quick Add" on product cards or go to product detail
4. **Update Cart**: Change quantities or remove items in the cart
5. **Submit Contact Form**: Fill out the contact form (with validation)

---

## 🎨 Customization

### Change Colors
Edit `tailwind.config.js`:
```javascript
colors: {
  primary: '#3B82F6',    // Change this
  secondary: '#10B981',  // Change this
  accent: '#F59E0B',     // Change this
}
```

### Add Products
Edit `src/data/products.json` to add more products

### Modify Styles
Edit `src/index.css` for global styles

---

## 📱 Test Responsive Design

- Resize your browser window
- Use browser DevTools (F12) to test mobile views
- Try different screen sizes

---

## 🐛 Troubleshooting

### Port Already in Use
If port 5173 is busy, Vite will automatically use the next available port.

### Dependencies Not Installing
Try:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Build Errors
Make sure you're using Node.js v16 or higher:
```bash
node --version
```

---

## 📚 Learn More

- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com)
- [Vite Documentation](https://vitejs.dev)
- [React Router Documentation](https://reactrouter.com)

---

**Happy Coding! 🎉**
