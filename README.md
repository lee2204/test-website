# Linear-inspired Website

A modern, responsive website inspired by Linear.app's beautiful design system. This project demonstrates how to create a professional-looking website using Linear's design principles, color palette, typography, and component styles.

## 🎨 Features

- **Modern Design**: Clean, minimalist interface inspired by Linear.app
- **Responsive Layout**: Fully responsive design that works on all devices
- **Interactive Components**: Smooth animations and hover effects
- **Theme System**: Complete design system with colors, typography, and components
- **Performance Optimized**: Fast loading with optimized CSS and JavaScript

## 🚀 Quick Start

### Option 1: Simple HTTP Server
```bash
# Install dependencies
npm install

# Start development server
npm start
```

### Option 2: Live Server (with auto-reload)
```bash
# Install dependencies
npm install

# Start live server
npm run dev
```

### Option 3: Direct File Opening
Simply open `index.html` in your web browser.

## 📁 Project Structure

```
linear-inspired-website/
├── index.html              # Main HTML file
├── styles.css              # Complete CSS styles
├── script.js               # JavaScript functionality
├── linear-theme.json       # Design system theme data
├── linear-theme-analyzer.js # Theme extraction script
├── package.json            # Project configuration
└── README.md              # This file
```

## 🎨 Design System

The project includes a comprehensive design system based on Linear.app's visual language:

### Colors
- **Primary**: Blue color palette (#3b82f6)
- **Secondary**: Gray color palette (#6b7280)
- **Accent**: Green color palette (#10b981)
- **Semantic**: Success, warning, error colors

### Typography
- **Font Family**: Inter (primary), JetBrains Mono (monospace)
- **Font Sizes**: 12px to 128px scale
- **Font Weights**: 100 to 900
- **Line Heights**: Tight to loose options

### Components
- **Buttons**: Primary, secondary, ghost variants
- **Cards**: Base, elevated, and interactive states
- **Inputs**: Form elements with focus states
- **Badges**: Status indicators
- **Navigation**: Responsive navbar with mobile menu

### Layout
- **Container**: Max-width 1200px with responsive padding
- **Grid**: 12-column responsive grid system
- **Spacing**: Consistent spacing scale
- **Breakpoints**: Mobile-first responsive design

## 🛠️ Customization

### Theme Customization
Edit `linear-theme.json` to customize:
- Color palettes
- Typography settings
- Component styles
- Layout configurations
- Animation settings

### CSS Custom Properties
The CSS uses custom properties (CSS variables) for easy theming:
```css
:root {
  --color-primary-500: #3b82f6;
  --color-gray-900: #111827;
  --font-family-sans: 'Inter', sans-serif;
  /* ... more variables */
}
```

### Adding New Components
1. Define styles in `styles.css`
2. Add HTML structure in `index.html`
3. Add interactions in `script.js`
4. Update theme data in `linear-theme.json`

## 📱 Responsive Design

The website is fully responsive with breakpoints:
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

## ⚡ Performance Features

- **Optimized CSS**: Efficient selectors and minimal redundancy
- **Debounced Events**: Smooth scroll and resize handling
- **Intersection Observer**: Efficient scroll-based animations
- **Minimal JavaScript**: Lightweight interactions
- **Modern CSS**: Uses CSS Grid and Flexbox

## 🎯 Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

If you have any questions or need help:
- Open an issue on GitHub
- Check the documentation
- Review the code comments

## 🙏 Acknowledgments

- **Linear.app** for the beautiful design inspiration
- **Inter font** by Rasmus Andersson
- **Heroicons** for the SVG icons
- **Modern CSS** techniques and best practices

---

Built with ❤️ using Linear's design principles
