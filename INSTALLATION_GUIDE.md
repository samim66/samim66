# MyStore - Complete Installation Guide

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: Version 16.0 or higher
- **npm**: Version 7.0 or higher (comes with Node.js)

### Check Your Versions

```bash
node --version   # Should be v16.0.0 or higher
npm --version    # Should be 7.0.0 or higher
```

If you need to install Node.js, visit: https://nodejs.org/

---

## 🚀 Installation Steps

### Step 1: Navigate to Project Directory

```bash
cd mystore
```

### Step 2: Install Dependencies

This will install all required packages including React, React Router, Tailwind CSS, and Vite.

```bash
npm install
```

**Expected output:**
```
added 176 packages, and audited 176 packages in Xs
found 0 vulnerabilities
```

### Step 3: Verify Installation

Check that all dependencies are installed correctly:

```bash
npm list --depth=0
```

You should see:
- react@18.3.1
- react-dom@18.3.1
- react-router-dom@7.1.1
- tailwindcss@4.0.x
- vite@7.1.x

---

## 🎯 Running the Application

### Development Mode

Start the development server with hot reload:

```bash
npm run dev
```

**Expected output:**
```
VITE v7.1.12  ready in XXX ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
➜  press h + enter to show help
```

**Open your browser to:** `http://localhost:5173`

### Production Build

Build the application for production:

```bash
npm run build
```

**Expected output:**
```
vite v7.1.12 building for production...
✓ 51 modules transformed.
dist/index.html                   0.85 kB │ gzip:  0.46 kB
dist/assets/index-*.css          25.35 kB │ gzip:  5.48 kB
dist/assets/index-*.js          274.47 kB │ gzip: 83.82 kB
✓ built in 1.5s
```

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

---

## 🔍 Troubleshooting

### Issue: Port 5173 Already in Use

**Solution:** Vite will automatically use the next available port (5174, 5175, etc.)

Or manually specify a port:
```bash
npm run dev -- --port 3000
```

### Issue: Dependencies Not Installing

**Solution 1:** Clear npm cache
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Solution 2:** Use a different registry
```bash
npm install --registry=https://registry.npmjs.org/
```

### Issue: Build Errors

**Solution:** Ensure you're using Node.js v16 or higher
```bash
node --version
```

If your version is older, update Node.js from https://nodejs.org/

### Issue: Module Not Found Errors

**Solution:** Reinstall dependencies
```bash
rm -rf node_modules
npm install
```

### Issue: Tailwind Styles Not Loading

**Solution:** Ensure PostCSS is configured correctly
```bash
# Check if postcss.config.js exists
ls postcss.config.js

# Rebuild the project
npm run build
```

---

## 📁 Project Structure After Installation

```
mystore/
├── node_modules/          # Dependencies (created after npm install)
├── public/                # Static assets
│   └── vite.svg
├── src/                   # Source code
│   ├── components/        # Reusable components
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── ProductCard.jsx
│   │   └── SearchBar.jsx
│   ├── pages/            # Page components
│   │   ├── Home.jsx
│   │   ├── ProductDetail.jsx
│   │   ├── Cart.jsx
│   │   └── Contact.jsx
│   ├── context/          # State management
│   │   └── CartContext.jsx
│   ├── data/             # Static data
│   │   └── products.json
│   ├── assets/           # Images, icons
│   │   └── react.svg
│   ├── App.jsx           # Main app component
│   ├── main.jsx          # Entry point
│   └── index.css         # Global styles
├── index.html            # HTML template
├── package.json          # Dependencies and scripts
├── package-lock.json     # Locked dependency versions
├── vite.config.js        # Vite configuration
├── tailwind.config.js    # Tailwind configuration
├── postcss.config.js     # PostCSS configuration
├── eslint.config.js      # ESLint configuration
├── .gitignore            # Git ignore rules
├── README.md             # Full documentation
├── QUICKSTART.md         # Quick start guide
├── PROJECT_SUMMARY.md    # Project overview
└── FEATURES.md           # Features checklist
```

---

## 🧪 Testing the Installation

### 1. Check Home Page
- Navigate to `http://localhost:5173`
- You should see the hero banner and product grid
- Try searching for products
- Try filtering by category

### 2. Check Product Detail
- Click on any product card
- You should see product images, details, and options
- Try selecting different sizes and colors
- Try adding to cart

### 3. Check Cart
- Add some products to cart
- Navigate to cart page
- Try updating quantities
- Try removing items

### 4. Check Contact Page
- Navigate to contact page
- Try submitting the form with invalid data (should show errors)
- Try submitting with valid data (should show success)

### 5. Check Responsive Design
- Resize your browser window
- Open DevTools (F12) and test mobile views
- Try different screen sizes

---

## 📦 Available Scripts

| Command | Description |
|---------|-------------|
| `npm install` | Install all dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

---

## 🌐 Browser Support

The application works on:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)

---

## 🔧 Configuration Files

### package.json
Contains all dependencies and scripts. Do not modify unless adding new packages.

### vite.config.js
Vite build configuration. Default settings work for most cases.

### tailwind.config.js
Tailwind CSS configuration with custom colors and animations.

### postcss.config.js
PostCSS configuration for Tailwind CSS processing.

---

## 📚 Next Steps

After successful installation:

1. **Read the Documentation**
   - Check `README.md` for detailed features
   - Review `QUICKSTART.md` for quick reference
   - See `PROJECT_SUMMARY.md` for overview

2. **Explore the Code**
   - Start with `src/App.jsx` to understand routing
   - Check `src/context/CartContext.jsx` for state management
   - Review components in `src/components/`

3. **Customize**
   - Modify colors in `tailwind.config.js`
   - Add products in `src/data/products.json`
   - Update styles in `src/index.css`

4. **Deploy**
   - Build for production: `npm run build`
   - Deploy to Vercel, Netlify, or your preferred platform

---

## 🆘 Getting Help

If you encounter issues:

1. Check this guide's troubleshooting section
2. Review the error message in the terminal
3. Check browser console for errors (F12)
4. Ensure all prerequisites are met
5. Try reinstalling dependencies

---

## ✅ Installation Checklist

- [ ] Node.js v16+ installed
- [ ] npm v7+ installed
- [ ] Navigated to `mystore` directory
- [ ] Ran `npm install` successfully
- [ ] Ran `npm run dev` successfully
- [ ] Opened `http://localhost:5173` in browser
- [ ] Verified all pages load correctly
- [ ] Tested cart functionality
- [ ] Tested search and filter
- [ ] Tested form validation
- [ ] Checked responsive design

---

## 🎉 Success!

If you can see the MyStore homepage with products, congratulations! Your installation is complete.

**Happy coding!** 🚀

---

*For more information, see README.md*
