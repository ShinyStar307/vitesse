# Vitesse Nuxt

A modern Nuxt.js application built with Vitesse, featuring TypeScript, UnoCSS, Pinia, and PWA support.

## Features

- ⚡ [Nuxt 3](https://nuxt.com/) - The Vue.js framework for building web applications
- 🎨 [UnoCSS](https://unocss.dev/) - The instant atomic CSS engine
- 🍍 [Pinia](https://pinia.vuejs.org/) - Intuitive state management for Vue.js
- 🔥 [VueUse](https://vueuse.org/) - Collection of essential Vue composition utilities
- 📱 [PWA](https://vite-pwa-org.github.io/) - Progressive Web App support
- 🌙 [Color Mode](https://color-mode.nuxtjs.org/) - Dark and Light mode
- 📦 [TypeScript](https://www.typescriptlang.org/) - Type-safe JavaScript
- 🔧 [ESLint](https://eslint.org/) - Code linting and formatting

## Quick Start

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd vitesse-nuxt

# Install dependencies
pnpm install

# Start development server
pnpm dev

# Or with PWA support
pnpm dev:pwa
```

### Build for Production

```bash
# Build the application
pnpm build

# Generate static site
pnpm generate

# Preview the build
pnpm preview
```

## Project Structure

```
├── app/
│   ├── components/     # Vue components
│   ├── composables/    # Vue composables
│   ├── config/         # Configuration files
│   ├── constants/      # Application constants
│   ├── layouts/        # Layout components
│   ├── pages/          # Page components (file-based routing)
│   └── app.vue         # Root component
├── public/             # Static assets
├── server/
│   └── api/            # Server API routes
├── nuxt.config.ts      # Nuxt configuration
├── uno.config.ts       # UnoCSS configuration
├── tsconfig.json       # TypeScript configuration
└── package.json        # Dependencies and scripts
```

## Development

### Available Scripts

- `pnpm dev` - Start development server
- `pnpm dev:pwa` - Start development server with PWA support
- `pnpm build` - Build for production
- `pnpm generate` - Generate static site
- `pnpm preview` - Preview production build
- `pnpm start` - Start production server
- `pnpm start:generate` - Serve generated static site
- `pnpm lint` - Run ESLint
- `pnpm typecheck` - Run TypeScript type checking
- `pnpm prepare` - Prepare Nuxt (run automatically after install)

### Code Quality

This project uses ESLint for code linting and formatting. Run `pnpm lint` to check your code.

### TypeScript

The project is fully typed with TypeScript. Run `pnpm typecheck` to validate types.

## Deployment

### Netlify

The project includes a `netlify.toml` configuration for easy deployment on Netlify.

### Docker

A `Dockerfile` is provided for containerized deployment.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
