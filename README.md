# AffiliateHub 🎯

A beautiful, modern directory of curated tech tools and SaaS products with affiliate links. Built for creators, entrepreneurs, and builders looking for the best tools.

## Features

✨ **Modern Design**
- Responsive, mobile-first interface
- Dark mode support with system preference detection
- Smooth animations and transitions
- Beautiful gradient elements

🔍 **Powerful Discovery**
- Real-time search across tool names and descriptions
- Filter by category (Hosting, Design, Marketing, Dev Tools, Productivity, Analytics, Email)
- Instant results with zero page load

📦 **Curated Tools**
- Hand-picked SaaS products and services
- Detailed features and pricing
- User ratings and testimonials
- Direct affiliate links

⚡ **Fast & Lightweight**
- No build step required
- Single HTML file with embedded CSS/JavaScript
- Uses Tailwind CSS CDN + Alpine.js
- Fast load times and smooth interactions

## Quick Start

### Local Development
```bash
# Clone the repo
git clone https://github.com/yourusername/affiliate-hub.git
cd affiliate-hub

# Run a simple server
python3 -m http.server 8000

# Open http://localhost:8000 in your browser
```

### Deployment

#### Vercel (Recommended)
```bash
vercel deploy
```

#### GitHub Pages
```bash
# Push to main branch and enable Pages in repo settings
git push origin main
```

#### Netlify
```bash
# Connect repo and deploy automatically
```

## Adding New Tools

Edit `index.html` and add to the `tools` array in the Alpine.js component:

```javascript
{
    id: 13,
    name: 'Tool Name',
    category: 'Category Name',
    emoji: '🎯',
    description: 'Brief description of what this tool does.',
    features: ['Feature 1', 'Feature 2', 'Feature 3'],
    pricing: 'Free to $99/mo',
    rating: 4.8,
    affiliateLink: 'https://youraffiliatelink.com'
}
```

## Categories

- **Hosting** - Web hosting, deployment platforms
- **Design** - Design tools, UI/UX software
- **Marketing** - Email marketing, CRM, analytics
- **Dev Tools** - Development platforms, databases
- **Productivity** - Note-taking, task management
- **Analytics** - Data analytics, tracking
- **Email** - Email marketing, newsletters

## Customization

### Change Brand Colors
Update the gradient colors in the header and buttons:
```html
<header class="bg-gradient-to-r from-purple-600 to-blue-600">
```

### Modify Categories
Edit the `categories` array in the Alpine.js component.

### Update Footer
Edit the footer section with your own links and information.

## Affiliate Program

This site includes affiliate links that help support our work. We recommend products we genuinely use and believe in. 

When you use our affiliate links:
- You pay the same price
- We earn a small commission
- You help us maintain and improve this directory

## Technologies Used

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework
- **Alpine.js** - Lightweight JavaScript framework
- **No build tools** - Works directly in the browser

## Performance

- **Page Load**: < 1s
- **Lighthouse Score**: 95+
- **Mobile Friendly**: Fully responsive
- **Accessibility**: WCAG compliant

## Contributing

Have a tool recommendation? Issues or suggestions?

1. Fork the repo
2. Add your tool to the `tools` array
3. Submit a pull request

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Support

Found value in AffiliateHub? 

- ⭐ Star the repo
- 🐦 Share on Twitter
- 💬 Recommend a tool

---

Built with ❤️ for creators everywhere.
