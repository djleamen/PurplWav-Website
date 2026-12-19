# Copilot Instructions for PurplWav

## Project Overview

PurplWav is a family-run epilepsy awareness, outreach, and research campaign website. The project provides:
- Information about epilepsy facts, types, and statistics
- Resources for individuals and families affected by epilepsy in Durham Region
- First aid guidance for seizure response
- The story of Aydin, the campaign's young ambassador
- Contact information and social media links

The website is deployed on AWS using Amplify.

## Technology Stack

- **Framework**: Vue.js 3 with Composition API
- **Language**: TypeScript
- **Build Tool**: Vite 7
- **UI Framework**: Vuetify 3
- **Routing**: Vue Router 4
- **Icons**: Material Design Icons (@mdi/font)
- **Deployment**: AWS Amplify

## Development Setup

### Installation
```bash
npm install --legacy-peer-deps
```
Note: Use `--legacy-peer-deps` due to peer dependency conflicts between Vite 7 and @vitejs/plugin-vue 5.

### Development Commands
- `npm run dev` - Start development server
- `npm run build` - Build for production (runs type-check and build-only)
- `npm run preview` - Preview production build
- `npm run type-check` - Run TypeScript type checking
- `npm run build-only` - Build without type checking

## Code Style and Conventions

### Vue Components
- Use **Composition API** with `<script setup lang="ts">` syntax
- TypeScript is the primary language for all new components
- Components are located in `src/components/`
- Single File Components (SFC) with structure: `<script>`, `<template>`, `<style>`

### TypeScript
- Strict mode is enabled
- Use explicit types where possible
- Path alias `@/` points to `src/` directory
- ESNext target and module system

### Naming Conventions
- Components: PascalCase (e.g., `Home.vue`, `EpilepsyFacts.vue`)
- Routes: kebab-case in URLs (e.g., `/epilepsy-facts`, `/first-aid`)
- CSS classes: BEM-like convention with kebab-case (e.g., `hero-content`, `feature-card`)

### Styling
- Scoped styles in Vue components
- Custom CSS with modern features
- Purple/violet theme colors for brand consistency (#7c3aed primary color)
- Responsive design with mobile-first approach

### Router Configuration
- Client-side routing with HTML5 history mode
- Smooth scroll behavior on route changes
- All routes defined in `src/router/index.ts`

## File Structure

```
/
├── .github/              # GitHub configuration
├── .vscode/              # VS Code settings
├── public/               # Static assets
├── src/
│   ├── assets/           # Images, logos, and media
│   ├── components/       # Vue components (pages)
│   ├── router/           # Vue Router configuration
│   ├── App.vue           # Root component with navigation
│   └── main.ts           # Application entry point
├── types/                # TypeScript type definitions
├── amplify.yml           # AWS Amplify deployment config
├── vite.config.ts        # Vite configuration
└── tsconfig.*.json       # TypeScript configurations
```

## Component Organization

All main page components are in `src/components/`:
- `Home.vue` - Landing page with hero section and features
- `About.vue` - Information about PurplWav's history and team
- `EpilepsyFacts.vue` - Educational content about epilepsy
- `Resources.vue` - Local Durham Region resources
- `FirstAid.vue` - Seizure first aid information
- `Aydin.vue` - Aydin's personal story and journey
- `Contact.vue` - Social media and contact links

## Important Guidelines

### When Working with This Codebase

1. **Brand Consistency**: Maintain the purple/violet color scheme and PurplWav branding throughout
2. **Accessibility**: Ensure all content is accessible, especially given the medical/health focus
3. **Responsive Design**: Test on mobile, tablet, and desktop viewports
4. **Content Sensitivity**: Handle epilepsy-related content with care and accuracy
5. **Image Optimization**: Large image assets should be optimized for web performance
6. **TypeScript First**: Write new code in TypeScript, not JavaScript

### Code Quality

- Run `npm run type-check` before committing
- Ensure the build completes successfully with `npm run build`
- Follow existing component patterns and structure
- Use Vue 3 Composition API patterns consistently
- Maintain scoped styles in components

### Dependencies

- Use `--legacy-peer-deps` when adding new packages
- Check for compatibility with Vite 7 and Vue 3.5+
- Prefer packages that support ESM

## Testing

Currently, no test infrastructure is set up. When adding tests:
- Consider Vitest for unit testing (aligns with Vite)
- Use Vue Test Utils for component testing
- Add test scripts to package.json

## Deployment

The project is configured for AWS Amplify deployment:
- Configuration in `amplify.yml`
- Build command: `npm run build`
- Output directory: `dist/`

## Contributing

Follow the guidelines in CONTRIBUTING.md for:
- Reporting bugs and feature requests
- Creating pull requests
- Code of conduct adherence

## Contact

For project questions, contact: dilara_leamen@icloud.com
