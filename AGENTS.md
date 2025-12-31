# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a uni-app cross-platform development template built with Vue 3. It provides a modern foundation for developing applications that can run on multiple platforms including H5, WeChat Mini Program, Alipay Mini Program, and native mobile apps.

## Tech Stack

- **Frontend Framework**: uni-app 3.0.0 + Vue 3.4.21
- **Build Tool**: Vite 5.2.8
- **State Management**: Pinia 2.2.4
- **Styling**: Tailwind CSS 3.4.19 + weapp-tailwindcss 4.9.2 (mini-program compatible)
- **Preprocessor**: Sass 1.97.1
- **Type Checking**: TypeScript 5.9.3
- **Code Linting**: ESLint 9.39.1
- **Internationalization**: Vue I18n 9.1.9
- **Package Manager**: pnpm 9.6.0 (required)

## Development Commands

```bash
# Install dependencies
pnpm install

# Development
pnpm dev                    # WeChat Mini Program (default)
pnpm dev:h5                 # H5 development
pnpm dev:app                # App development
pnpm dev:mp-alipay          # Alipay Mini Program
pnpm dev:mp-baidu           # Baidu Mini Program
pnpm dev:mp-qq              # QQ Mini Program

# Build
pnpm build                  # Build H5 (default)
pnpm build:mp-weixin        # Build WeChat Mini Program
pnpm build:h5               # Build H5
pnpm build:app              # Build App
pnpm build:mp-alipay        # Build Alipay Mini Program

# WeChat Mini Program Tools
pnpm open:dev               # Open dev build in WeChat DevTools
pnpm open:build             # Open production build in WeChat DevTools
pnpm upload:dev             # Upload dev version to WeChat
pnpm upload:build           # Upload production version to WeChat

# Code Quality
pnpm lint                   # Run ESLint and auto-fix
```

## Architecture

### Project Structure
- `src/main.ts` - Application entry point
- `src/App.vue` - Root component
- `src/pages.json` - Page routing configuration (uni-app specific)
- `src/manifest.json` - Application configuration
- `src/theme.json` - Theme configuration
- `src/uni.scss` - Global styles
- `src/pages/` - Page components
- `src/components/` - Reusable components
- `src/stores/` - Pinia state management stores
- `src/static/` - Static assets (images, fonts, etc.)
- `src/auto-imports.d.ts` - Auto-imported types
- `src/env.d.ts` - Environment type definitions

### Supported Platforms
This uni-app project supports compilation to multiple platforms:
- **H5**: Web browsers
- **Mini Programs**: WeChat, Alipay, Baidu, QQ, Toutiao, Kuaishou, Lark, JD, XHS
- **App**: iOS and Android (via uni-app-plus)
- **Quick App**: Various quick app platforms

### Data Flow
1. Components fetch and manage data via Pinia stores in `src/stores/`
2. Page routing is configured in `src/pages.json`
3. App-level configuration in `src/manifest.json`
4. Global styles in `src/uni.scss`
5. Components render using Vue 3 composition API and Tailwind CSS

## Code Style

### TypeScript
- TypeScript strict mode enabled
- Avoid using `any` — prefer explicit or generic types
- Use composition API over options API
- Use **single quotes** and **no semicolons**

### Tailwind CSS

**Class Attribute Ordering:**
When writing Tailwind classes, follow this order for consistency:
1. **Layout classes**: `flex`, `grid`, `justify-*`, `items-*`, `flex-wrap`, `flex-1`, `flex-grow`, etc.
2. **Spacing classes**: `m*`, `p*`, `mx*`, `my*`, `mb*`, `mt*`, `gap-*`, etc.
3. **Size classes**: `w*`, `h*`, `min-w*`, `max-h*`, etc.
4. **Other styles**: `rounded*`, `shadow*`, `border*`, `transition-*`, `transform-*`, etc.
5. **Color classes (last)**: `bg-*`, `text-*`, `border-*`, `from-*`, `to-*`, `via-*`, `decoration-*`, etc.

**Example:**
```vue
<!-- Good: Layout → Spacing → Size → Other → Colors -->
<view class="flex justify-center mx-4 mt-6 rounded-lg p-6 shadow-md bg-white text-gray-800">
```

**HTML Comments:**
- Remove all unnecessary HTML comments (e.g., `<!-- Page Title -->`, `<!-- Button Group -->`)
- Only keep essential comments for complex business logic explanations
- Keep code clean and self-documenting

**Styling Best Practices:**
- Prefer Tailwind utility classes over custom CSS
- Use Tailwind's responsive prefixes: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`
- Use state variants: `hover:`, `active:`, `focus:`
- For complex component styles, use `<style lang="scss" scoped>`

### General Guidelines
- Keep code clean, modular, and maintainable
- Follow existing ESLint/Prettier rules
- Use auto-imported components and hooks when available
- Prefer functional patterns and composition over classes

## Project Notes

- Package manager: **pnpm** (enforced via postinstall hook)
- Source code: located in `src/`
- Current version: 0.0.0
- Do not modify `.env` or other local config files
- The project uses weapp-tailwindcss for Tailwind CSS compatibility with mini-programs
- Postinstall hook runs `weapp-tw patch` automatically to patch Tailwind for mini-program support
- Developer manually starts and stops the development server

## Important Notes

- This is a uni-app project, not a standard Vue web project
- Page routing is configured in `src/pages.json`, not Vue Router
- Component auto-import may be configured in build tools
- Tailwind CSS is patched for mini-program compatibility via weapp-tailwindcss
- The project supports SSR (Server-Side Rendering) for H5 via `pnpm dev:h5:ssr` and `pnpm build:h5:ssr`
- Mini-program specific APIs and lifecycle hooks are available via uni-app
- Always test on target platforms (especially mini-programs) as behavior may differ from H5
