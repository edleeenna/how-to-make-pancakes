# Pancake Recipe Collection 🥞

A beautiful, responsive recipe website built with Astro, featuring delicious pancake recipes.

## Features

- 🎨 Modern, stylish design with warm color palette
- 📱 Fully responsive layout
- ⚡ Fast static site generation with Astro
- 🍳 Easy-to-read recipe format with ingredients and step-by-step instructions
- 💡 Helpful tips and tricks for perfect pancakes

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser to `http://localhost:4321`

## Building for Production

Build the static site:
```bash
npm run build
```

The built files will be in the `dist/` directory, ready to be deployed to any static hosting service.

Preview the production build locally:
```bash
npm run preview
```

## Project Structure

```
/
├── public/
│   └── favicon.svg          # Site favicon
├── src/
│   ├── components/
│   │   └── Recipe.astro     # Recipe component
│   ├── layouts/
│   │   └── BaseLayout.astro # Base HTML layout
│   └── pages/
│       └── index.astro      # Homepage with pancake recipe
├── astro.config.mjs         # Astro configuration
├── package.json             # Dependencies and scripts
└── tsconfig.json            # TypeScript configuration
```

## Adding More Recipes

To add more pancake recipes in the future:

1. Create new pages in `src/pages/` (e.g., `blueberry-pancakes.astro`)
2. Use the same `Recipe` component with different data
3. Add navigation links between recipes
4. Consider creating a recipe index page

Example:
```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Recipe from '../components/Recipe.astro';

const recipe = {
  title: "Blueberry Pancakes",
  description: "...",
  prepTime: "10 minutes",
  cookTime: "15 minutes",
  servings: "4 servings",
  ingredients: [
    { amount: "2 cups", item: "all-purpose flour" },
    // ... more ingredients
  ],
  instructions: [
    "Step 1...",
    // ... more steps
  ],
  tips: [
    "Tip 1...",
    // ... more tips
  ]
};
---

<BaseLayout title="Blueberry Pancakes">
  <Recipe {...recipe} />
</BaseLayout>
```

## Technologies Used

- [Astro](https://astro.build/) - Static site generator
- TypeScript - Type safety
- CSS - Styling with CSS custom properties

## Deployment

The `dist/` folder contains static files that can be deployed to any static hosting service:
- Netlify
- Vercel
- GitHub Pages
- AWS S3 + CloudFront (with Terraform)
- Any other static hosting provider

## License

MIT

## Future Enhancements

- [ ] Add more pancake recipes
- [ ] Recipe search functionality
- [ ] Print-friendly recipe cards
- [ ] Recipe ratings and comments
- [ ] Nutritional information
- [ ] Recipe categories and tags