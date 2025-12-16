# Neon Dash UI Kit

## 🏗 Architecture & Design Decisions

### 1. Simulated Monorepo Structure
While this environment requires a flat file output, the project is structured conceptually to separate concerns as requested:
- `components/ui`: Represents the `packages/ui` library. These are pure, presentational components (dumb components).
- `App.tsx`: Represents `apps/storybook` or the consuming application. It holds the state and handles data fetching.

### 2. Styling Strategy: Tailwind JIT & Theming
- **Variables**: We use `tailwind.config.js` extended with a `neon` color palette. This allows for centralized theme updates. If the accent color needs to change from Cyan to Magenta, it's a one-line change.
- **Glow-as-State**: Instead of simple color swaps, we utilize `shadow-neon` and `drop-shadow-neon` for hover states. This mimics the light emission of a real dashboard interface.
- **Dark Mode First**: The base HTML has the `dark` class. The `ThemeProvider` manages this class on the `<html>` root, ensuring future-proofing for light mode, even if the current design is optimized for dark.

### 3. Component "Primitives"
- **NeonSlider**: Instead of relying on external npm packages that might break in this preview (like Radix), we implemented a **Headless-style** slider from scratch. It strictly separates logic (pointer events, keyboard navigation, aria-roles) from styling (Tailwind classes). It is fully accessible via keyboard (Arrow keys) and screen readers.
- **DynamicDataGrid**: Implements **virtualization** (windowing) manually. Rendering 1000 DOM nodes kills performance. Our grid calculates only the visible slice based on `scrollTop`, maintaining 60fps scrolling even with massive datasets.

### 4. Testing
- **Vitest**: Chosen for its speed and native TypeScript support. The included test files demonstrate how we verify accessibility (checking `aria-label`, `role="button"`) rather than just checking if text exists.

## 🚀 Usage

The `App.tsx` serves as a live styleguide. Toggle between "Dashboard" (feature integration) and "UI Kit" (isolated components) to view the system in action.
# neonguard
