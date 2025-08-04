# Multi-Theme Switcher App

A React TypeScript application with three dynamic themes, responsive design, and real-time API integration.

## 🚀 Features

- **3 Distinct Themes**: Minimalist, Dark Professional, Colorful Playful
- **Theme Persistence**: Saves theme choice in localStorage
- **Responsive Design**: Works on all devices
- **API Integration**: Real product data from FakeStore API
- **Multiple Pages**: Home, About, Contact with routing
- **Smooth Animations**: Theme transitions with 500ms duration

## 🛠️ Quick Setup

### Prerequisites
- Node.js 18+ 
- npm

### Installation
```bash
# Create React app
npx create-react-app multi-theme-app --template typescript
cd multi-theme-app

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Start development server
npm start
```

### Configure Tailwind
Update `tailwind.config.js`:
```js
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: { extend: {} },
  plugins: [],
}
```

Update `src/index.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@import url('https://fonts.googleapis.com/css2?family=Pacifico&display=swap');
```

Replace `src/App.tsx` with the provided multi-theme component code.

## 🎨 Themes

1. **Theme 1**: Light, minimalist, sans-serif fonts
2. **Theme 2**: Dark mode, sidebar layout, serif fonts  
3. **Theme 3**: Colorful gradients, card layout, cursive fonts

## 📁 Project Structure

```
src/
├── App.tsx          # Main component with all themes
├── index.tsx        # Entry point
├── index.css        # Tailwind imports
└── ...
```

## 🔧 Scripts

- `npm start` - Development server
- `npm run build` - Production build
- `npm test` - Run tests

## 🌐 Live Demo

Open `http://localhost:3000` and use the dropdown to switch between themes.

## 📱 Responsive Breakpoints

- Mobile: < 768px
- Tablet: 768px - 1024px  
- Desktop: > 1024px

## 🔒 Security Features

- TypeScript type safety
- HTTPS API calls
- XSS protection via React
- Environment variables for config

---

**Built with React 18, TypeScript, Tailwind CSS**
