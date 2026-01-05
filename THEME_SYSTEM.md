# PixelPro Theme System

## Overview

PixelPro now includes a comprehensive dark/light mode system with the following features:

- **System Detection**: Automatically detects and applies system dark/light preference
- **Manual Toggle**: Provides toggle button with smooth transition animations
- **Persistence**: Remembers user's manual preference across sessions
- **Accessibility**: Ensures WCAG AA contrast ratios in both themes
- **Component Coverage**: All components support theming including code preview

## Implementation Details

### Files Created/Modified

1. **`src/contexts/ThemeContext.tsx`** - Theme context and provider
2. **`src/components/ThemeToggle.tsx`** - Theme toggle component with dropdown
3. **`src/hooks/useTheme.ts`** - Custom hook for theme management
4. **`src/components/Header.tsx`** - Updated to include theme toggle
5. **`src/App.tsx`** - Wrapped with ThemeProvider
6. **`src/index.css`** - Updated with light/dark mode variables and transitions
7. **`tailwind.config.ts`** - Enhanced with theme-aware animations
8. **`index.html`** - Added flash prevention script

### Theme Options

- **Light Mode**: Clean, bright interface with high contrast
- **Dark Mode**: Dark interface optimized for low-light environments
- **System**: Automatically follows OS preference and updates dynamically

### Usage

```tsx
import { useTheme } from '@/hooks/useTheme';

function MyComponent() {
  const { theme, setTheme, actualTheme } = useTheme();
  
  return (
    <div>
      <p>Current theme: {theme}</p>
      <p>Actual theme: {actualTheme}</p>
      <button onClick={() => setTheme('dark')}>Dark Mode</button>
    </div>
  );
}
```

### CSS Custom Properties

The theme system uses CSS custom properties that automatically update:

```css
/* Light mode (default) */
:root {
  --background: 0 0% 100%;
  --foreground: 222 84% 4.9%;
  --primary: 187 94% 43%;
  /* ... */
}

/* Dark mode */
.dark {
  --background: 222 47% 6%;
  --foreground: 210 40% 98%;
  --primary: 187 94% 43%;
  /* ... */
}
```

### Accessibility Features

- WCAG AA contrast ratios maintained in both themes
- Focus rings with proper contrast
- High contrast mode support
- Screen reader friendly theme toggle
- Smooth transitions without motion for users with reduced motion preference

### Technical Features

- **Flash Prevention**: Script in index.html prevents flash of wrong theme
- **Smooth Transitions**: 300ms transitions for all theme-related properties
- **System Sync**: Automatically updates when system preference changes
- **Local Storage**: Persists user preference across sessions
- **TypeScript**: Full type safety for theme values

## Testing

To test the theme system:

1. **System Detection**: Change your OS theme preference and reload the page
2. **Manual Toggle**: Use the theme toggle in the header
3. **Persistence**: Refresh the page and verify your selection is remembered
4. **Transitions**: Watch for smooth color transitions when switching themes
5. **Accessibility**: Test with screen readers and keyboard navigation

## Browser Support

- Modern browsers with CSS custom properties support
- Graceful fallback for older browsers
- Respects user's motion preferences
- Works with high contrast mode