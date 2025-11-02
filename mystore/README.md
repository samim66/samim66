# MyStore - E-Commerce Website

A fully responsive, modern e-commerce website built with React and Tailwind CSS. Features a clean design, smooth animations, and complete shopping cart functionality.

![MyStore](https://img.shields.io/badge/React-18.3.1-blue) ![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-4.0-38bdf8) ![Vite](https://img.shields.io/badge/Vite-7.1-646cff)

## 🚀 Features

### Pages
- **Home Page**: Hero banner, trending products section, complete product grid with search and filter
- **Product Detail Page**: Image slider, size/color selection, quantity picker, add to cart & buy now
- **Cart Page**: View cart items, update quantities, remove items, see total price with checkout
- **Contact Page**: Contact form with validation, business info, Google Maps integration

### Components
- **Navbar**: Responsive navigation with cart icon and item count badge
- **Footer**: Links, social media icons, company information
- **ProductCard**: Reusable card component with hover effects and quick add
- **SearchBar**: Real-time search with category filtering

### Functionality
- ✅ Global state management with React Context API
- ✅ Real-time add/remove cart functionality
- ✅ Cart persistence with localStorage
- ✅ Search and filter products by name and category
- ✅ Form validation on contact page
- ✅ Smooth animations and transitions
- ✅ Fully responsive mobile-first design
- ✅ 12 dummy products with realistic data

## 📁 Project Structure

```
mystore/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx          # Navigation bar with cart
│   │   ├── Footer.jsx          # Footer with links and social icons
│   │   ├── ProductCard.jsx     # Reusable product card
│   │   └── SearchBar.jsx       # Search and filter component
│   ├── pages/
│   │   ├── Home.jsx            # Home page with products
│   │   ├── ProductDetail.jsx   # Product detail page
│   │   ├── Cart.jsx            # Shopping cart page
│   │   └── Contact.jsx         # Contact form page
│   ├── context/
│   │   └── CartContext.jsx     # Global cart state management
│   ├── data/
│   │   └── products.json       # Dummy product data (12 products)
│   ├── App.jsx                 # Main app component with routing
│   ├── main.jsx                # App entry point
│   └── index.css               # Global styles with Tailwind
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── README.md
```

## 🛠️ Tech Stack

- **React 18.3.1** - UI library
- **React Router DOM 7.1.1** - Client-side routing
- **Tailwind CSS 4.0** - Utility-first CSS framework
- **Vite 7.1** - Build tool and dev server
- **Context API** - State management for cart

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Steps

1. **Navigate to the project directory**
   ```bash
   cd mystore
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   - The app will be running at `http://localhost:5173`

## 🎯 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint

## 🎨 Design Features

### Color Scheme
- **Primary**: Blue (#3B82F6) - Main brand color
- **Secondary**: Green (#10B981) - Success and accents
- **Accent**: Amber (#F59E0B) - Highlights and badges

### Typography
- **Font**: Inter (Google Fonts)
- Clean, modern, and highly readable

### Animations
- Fade-in effects on page load
- Slide-up animations for content
- Smooth hover transitions on cards and buttons
- Scale effects on button interactions
- Bounce animation for cart badge

### Responsive Breakpoints
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## 🛒 Cart Features

- Add products with specific size and color
- Update quantities directly in cart
- Remove individual items
- Clear entire cart
- Persistent cart (saved in localStorage)
- Real-time total calculation
- Tax and shipping calculation
- Free shipping on orders over $50

## 📝 Form Validation

The contact form includes comprehensive validation:
- Name: Required, minimum 2 characters
- Email: Required, valid email format
- Message: Required, minimum 10 characters
- Real-time error messages
- Success notification on submission

## 🖼️ Product Data

Each product includes:
- ID, name, category
- Price and stock quantity
- Multiple images (3 per product)
- Available sizes and colors
- Description
- Trending status

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📱 Mobile Optimization

- Touch-friendly interface
- Responsive images
- Mobile-optimized navigation
- Optimized performance
- Fast loading times

## 🔧 Configuration

### Tailwind CSS
Custom configuration in `tailwind.config.js`:
- Custom colors (primary, secondary, accent)
- Custom animations
- Font family configuration

### Vite
Fast development server with:
- Hot Module Replacement (HMR)
- Optimized production builds
- Asset optimization

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

The optimized files will be in the `dist/` directory.

### Deploy to Vercel
```bash
npm install -g vercel
vercel
```

### Deploy to Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod
```

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Development

### Adding New Products
Edit `src/data/products.json` to add or modify products. Each product should follow this structure:

```json
{
  "id": 1,
  "name": "Product Name",
  "category": "Category",
  "price": 99.99,
  "description": "Product description",
  "image": "https://example.com/image.jpg",
  "images": ["url1", "url2", "url3"],
  "sizes": ["S", "M", "L"],
  "colors": ["Red", "Blue"],
  "trending": true,
  "stock": 50
}
```

### Customizing Colors
Update the color scheme in `tailwind.config.js`:

```javascript
colors: {
  primary: '#YourColor',
  secondary: '#YourColor',
  accent: '#YourColor',
}
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For questions or issues, please use the contact form in the application or open an issue on GitHub.

## ✨ Acknowledgments

- Images from Unsplash
- Icons created with SVG
- Fonts from Google Fonts
- Built with React and Tailwind CSS

---

**Built with ❤️ using React and Tailwind CSS**
