# Cinematic Login Experience

A beautiful, animated login page with theme toggle functionality built with vanilla HTML, CSS, and JavaScript using GSAP for smooth animations.

## Features

- 🎨 **Cinematic Animations**: Smooth character animations using GSAP
- 🌙 **Theme Toggle**: Switch between light and dark modes
- 📱 **Responsive Design**: Works on all device sizes
- ✨ **Interactive Elements**: Hover effects and form validation
- 🎭 **Glass Morphism**: Modern glassmorphism design
- 💾 **Persistent Theme**: Remembers your theme preference

## Technologies Used

- HTML5
- CSS3 (with CSS Variables)
- Vanilla JavaScript
- GSAP (GreenSock Animation Platform)
- Font Awesome Icons

## Deployment to Vercel

This project is ready for deployment to Vercel. Follow these steps:

### Method 1: Deploy via Vercel CLI

1. Install Vercel CLI globally:
   ```bash
   npm install -g vercel
   ```

2. Navigate to your project directory:
   ```bash
   cd your-project-directory
   ```

3. Deploy to Vercel:
   ```bash
   vercel
   ```

4. Follow the prompts to configure your project

### Method 2: Deploy via Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Sign in with your GitHub account
3. Click "New Project"
4. Import your repository
5. Vercel will automatically detect it's a static site
6. Click "Deploy"

### Method 3: Deploy via GitHub Integration

1. Push your code to a GitHub repository
2. Connect your GitHub account to Vercel
3. Select your repository
4. Vercel will automatically deploy on every push to main branch

## Project Structure

```
├── index.html          # Main HTML file
├── style.css           # CSS styles and animations
├── script.js           # JavaScript functionality
├── package.json        # Node.js dependencies
├── vercel.json         # Vercel configuration
└── README.md           # This file
```

## Local Development

To run this project locally:

1. Clone the repository
2. Open `index.html` in your browser, or
3. Use a local server:
   ```bash
   npx serve .
   ```

## Configuration

The project includes a `vercel.json` file with:
- Static site configuration
- Security headers
- Cache control for static assets
- SPA routing (all routes redirect to index.html)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this project for personal or commercial purposes.
