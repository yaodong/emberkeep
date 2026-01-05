# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
# Start Expo development server (clears cache)
yarn start

# Run on specific platforms
yarn ios          # Build and run on iOS
yarn android      # Build and run on Android
yarn web          # Start web development server

# Build for production
yarn build:web              # Standard web export
yarn build:web:optimized    # Optimized web build with Tamagui

# Testing
yarn test         # Run Jest tests in watch mode

# Tamagui utilities
yarn generate     # Generate Tamagui files
yarn check:tamagui   # Check Tamagui configuration
```

## Architecture Overview

This is a cross-platform React Native + Web application built with Expo and Tamagui.

**Key Technologies:**
- **Expo 54** with Expo Router for file-based routing
- **Tamagui** for cross-platform UI (styling works on iOS, Android, and Web)
- **React Native 0.81** with new architecture enabled
- **TypeScript** with strict mode
- **Biome** for linting/formatting (no console.log allowed)

**Directory Structure:**
- `app/` - Expo Router pages (file-based routing)
  - `(tabs)/` - Tab navigation group containing main screens
  - `_layout.tsx` - Root layout with providers and theme setup
- `components/` - Shared React components
  - `Provider.tsx` - Root provider wrapping Tamagui, Toast, and theme context
- `tamagui.config.ts` - Design tokens and theme configuration

**Routing Pattern:**
- File-based routing similar to Next.js
- Tab screens use `(tabs)/` grouped route
- Modal screens defined at root level with stack navigation

**Provider Architecture:**
- `Provider.tsx` wraps the app with Tamagui provider, Toast provider, and theme context
- Color scheme detection via `useColorScheme()` for automatic light/dark theme switching

## Monorepo Notes

This project is designed for monorepo use. Per README, react, react-dom, and react-native-web dependencies are managed upstream, not in this package directly.
