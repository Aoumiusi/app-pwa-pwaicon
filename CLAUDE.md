# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PWA Icon Generator is a standalone Progressive Web App tool that converts SVG code into multiple PNG icon formats required for PWA applications. This is a single-file web application with embedded CSS and JavaScript.

## Architecture

### Single-File PWA Structure
- `index.html` - Main application with embedded CSS and JavaScript
- `manifest.json` - PWA manifest configuration 
- `sw.js` - Service worker with cache-first strategy
- PNG icon files: `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`

### Core Functionality
The application provides three main functions:
1. **SVG Preview** (`updateSVGPreview()`) - Real-time SVG rendering in preview container
2. **Standard Icon Generation** (`svgToPng()`) - Converts SVG to PNG using Canvas API
3. **Maskable Icon Generation** (`createMaskableIcon()`) - Creates Android adaptive icons with background color and 60% safe zone scaling

### Technical Implementation
- **Canvas-based conversion**: Uses `HTMLCanvasElement` and `toDataURL()` for SVG-to-PNG conversion
- **Blob URL handling**: Creates temporary object URLs for SVG image loading
- **Async/await pattern**: Icon generation uses Promise-based async functions
- **Download mechanism**: Generated PNGs are provided as data URLs with download links

## Development Approach

### Running the Application
1. Open `index.html` directly in a browser for development
2. Serve via HTTP/HTTPS for PWA features and service worker testing
3. No build process required - direct file editing

### PWA Features
- **Service Worker**: Cache-first strategy with network fallback
- **Offline capability**: App functions offline after initial cache
- **Installable**: Can be installed to home screen via manifest
- **Responsive design**: Mobile-friendly with touch interactions

### Icon Generation Process
1. User pastes SVG code into textarea
2. Real-time preview updates via `input` event listener
3. Background color picker for maskable icons
4. Generate button triggers `generateIcons()` async function
5. Four icon variants created: 192px/512px standard and maskable
6. Icons displayed in grid with individual download links

## Code Patterns

### Canvas Operations
- Create canvas element with specified dimensions
- Use 2D context for drawing operations
- Handle image loading with Promise wrappers
- Clean up object URLs after use

### Maskable Icon Logic
- Fill canvas with user-selected background color
- Scale SVG to 60% of canvas size (safe zone compliance)
- Center the scaled SVG within the canvas
- Export as PNG data URL

### Event Handling
- Input event for real-time SVG preview updates
- Click event for icon generation
- Service worker registration on DOM content loaded
- Error handling for invalid SVG input

## Browser Compatibility
- Requires modern browser with Canvas API support
- Service Worker support needed for PWA features
- Blob URL and Object URL APIs required for SVG conversion
- File download via data URLs