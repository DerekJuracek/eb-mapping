# Migrate Mapping Components to Webpack React App

## Current State Analysis

The POC contains three mapping components in [`app/Mapping/`](app/Mapping/):

- [`MappingDynamic.tsx`](app/Mapping/MappingDynamic.tsx) - Fully interactive map (always rendered)
- [`MappingStaticToDynamic.tsx`](app/Mapping/MappingStaticToDynamic.tsx) - Static image that becomes interactive on click
- [`MappingStaticToPopup.tsx`](app/Mapping/MappingStaticToPopup.tsx) - Static image that opens modal with interactive map

Plus shared utilities:

- [`MapCommon.ts`](app/Mapping/MapCommon.ts) - Core map setup, clustering, popups, and interactions
- [`mapping.tsx`](app/mapping.tsx) - Switch component that routes to appropriate map type

**Good news**: These components are already plain React components. The only Next.js-specific elements are:

- `"use client"` directives (lines 1 in each component)
- Import of `Article` type from [`app/data/articles.ts`](app/data/articles.ts)

## What Needs to Change

### 1. Remove Next.js Directives

All four mapping component files start with `"use client"` (lines 1 of each file). This directive is Next.js-specific and must be removed for Webpack builds.

### 2. Replace Type Dependencies

The components import `Article` type from [`app/data/articles.ts`](app/data/articles.ts):

```6:app/Mapping/MappingDynamic.tsx
import type { Article } from "../data/articles";
```

Create a minimal interface in your target app containing only the fields the mapping components actually use:

```typescript
export interface MapArticle {
  origin: "india" | "default";
  size?: "large" | "small";
  language: string;
  bbox: [[number, number], [number, number]];
  type: "interactive" | "static-preview" | "popup";
  url: string;
  title: string;
  place_id?: string;
}
```

### 3. Extract Hardcoded Configuration

MapTiler API keys and style IDs are currently hardcoded in the components:

```14:17:app/Mapping/MappingDynamic.tsx
    const style =
      article.origin === "india"
        ? "https://api.maptiler.com/maps/019981e0-e17c-71b2-88c7-30c1b0eb8c2c/style.json?key=yyuND61jYywaYRD458Fx"
        : "https://api.maptiler.com/maps/019981be-496a-7bae-b225-a418c34d5d49/style.json?key=yyuND61jYywaYRD458Fx";
```

Move these to environment variables or a config file:

```typescript
// config/map.config.ts
export const MAP_CONFIG = {
  maptiler: {
    apiKey: process.env.REACT_APP_MAPTILER_KEY || 'your-key',
    styles: {
      india: '019981e0-e17c-71b2-88c7-30c1b0eb8c2c',
      default: '019981be-496a-7bae-b225-a418c34d5d49'
    }
  }
};
```

### 4. Handle Public Assets

The components reference assets from `public/`:

```27:app/Mapping/MapCommon.ts
  const res = await fetch("/gis/eb_locations_mendel.geojson");
```
```196:app/Mapping/MapCommon.ts
    const pinImage = await map.loadImage("/icons/brand_pin_large.png");
```

Copy these directories to your target app's `public/` folder:

- [`public/gis/`](public/gis/) - Contains GeoJSON files with location data
- [`public/icons/`](public/icons/) - Contains map pin images

### 5. Import Popup Styles

The popup styles from [`app/styles.css`](app/styles.css) need to be imported:

```1:41:app/styles.css
/* Popup container */
  .popup-card {
    font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
    min-width: 150px;
    border-radius: 10px;
    background: white;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
    padding: 12px 16px;
  }

  /* Title (main name) */
  .popup-title {
    font-size: 1rem;
    font-weight: 600;
    color: #0078ff;
    margin-bottom: 4px;
  }

  /* Subtitle or secondary text */
  .popup-subtitle {
    font-size: 0.85rem;
    color: #555;
    margin-bottom: 8px;
  }

  /* Article link button */
  .popup-link {
    display: inline-block;
    padding: 6px 10px;
    font-size: 0.85rem;
    font-weight: 500;
    color: #fff;
    background-color: #0078ff;
    border-radius: 6px;
    text-decoration: none;
    transition: background 0.2s ease;
  }

  .popup-link:hover {
    background-color: #005fcc;
  }
```

Add these to your global CSS or create a dedicated `map-popups.css` file.

### 6. Install Dependencies

Ensure your target app has these npm packages:

```json
{
  "dependencies": {
    "maplibre-gl": "^5.7.2",
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}
```

The MapLibre CSS import in each component will work as-is:

```7:app/Mapping/MappingDynamic.tsx
import "maplibre-gl/dist/maplibre-gl.css";
```

## Migration Steps

### Step 1: Prepare Target App Structure

Create this folder structure in your target app:

```
src/
├── components/
│   └── mapping/
│       ├── MappingDynamic.tsx
│       ├── MappingStaticToDynamic.tsx
│       ├── MappingStaticToPopup.tsx
│       ├── MapCommon.ts
│       └── index.tsx (the switch component)
├── types/
│   └── map.types.ts
├── config/
│   └── map.config.ts
└── styles/
    └── map-popups.css
```

### Step 2: Copy and Modify Components

1. **Copy all four files** from [`app/Mapping/`](app/Mapping/) and [`app/mapping.tsx`](app/mapping.tsx)
2. **Remove** `"use client"` from line 1 of each `.tsx` file
3. **Update** type imports to use your new `MapArticle` interface
4. **Update** [`MapCommon.ts`](app/Mapping/MapCommon.ts) to accept configuration as parameters instead of hardcoding

### Step 3: Create Configuration Module

Create a config file that externalizes all API keys and style IDs, making them environment-aware.

### Step 4: Copy Public Assets

Copy the required directories:

- [`public/gis/eb_locations_mendel.geojson`](public/gis/) → your target app's `public/gis/`
- [`public/icons/brand_pin_large.png`](public/icons/) → your target app's `public/icons/`

### Step 5: Add Styles

Copy the popup CSS classes from [`app/styles.css`](app/styles.css) into your global stylesheet or import as a dedicated CSS module.

### Step 6: Configure Webpack

Ensure your webpack configuration handles:

- CSS imports from `node_modules` (for MapLibre CSS)
- Static asset serving from `public/` directory
- Environment variables via `DefinePlugin` or similar

### Step 7: Update Component Signatures

The main switch component currently expects:

```6:app/mapping.tsx
export default function Mapping({ article, place_id, article_type }: { article: Article, place_id: string, article_type: string }) {
```

Note: `article_type` is passed but not used in the switch logic. The actual routing uses `article.type`. Consider if you need both parameters or just merge them.

## Component API Reference

### MappingDynamic

**Purpose**: Renders a fully interactive map immediately

**Props**:

- `article: MapArticle` - Article data with map configuration
- `place_id: string` - Google Place ID to highlight on map

**Behavior**:

- Uses MapTiler style based on `article.origin`
- Renders at size specified by `article.size` (large: full width, small: 300x300px)
- Calls `wireCommonMap()` to add clustering, popups, and interactions

### MappingStaticToDynamic

**Purpose**: Shows static map image, becomes interactive on click

**Props**: Same as MappingDynamic

**Behavior**:

- Constructs MapTiler Static API URL using `article.bbox`
- Shows "Click to view interactive map" overlay
- On click, destroys image and renders full interactive map
- State managed with `useState(isInteractive)`

### MappingStaticToPopup

**Purpose**: Shows static map image, opens modal with interactive map

**Props**: Same as MappingDynamic

**Behavior**:

- Similar to StaticToDynamic but opens full-screen modal instead
- Modal includes close button (top-right X)
- Modal dimensions: 90vw x 80vh with centered positioning
- State managed with `useState(open)`

### MapCommon (wireCommonMap)

**Purpose**: Shared logic for all three map types

**Function signature**:

```typescript
export function wireCommonMap(
  map: maplibregl.Map,
  article: Article,
  place_id: string,
  article_type: string
): void
```

**What it does**:

1. Loads GeoJSON data from `/gis/eb_locations_mendel.geojson`
2. Sets up map clustering (clusters split at zoom 9, radius 40px)
3. Adds three layers: clusters, cluster-count, unclustered-point
4. Handles cluster click to zoom
5. Loads custom pin icon and adds highlight layer for current `place_id`
6. Creates permanent popup for highlighted location
7. Adds hover popups for other locations (only after user interaction)
8. Implements bbox zoom animation for place/POI articles (not events)
9. Tracks interactions (pan, hover) via placeholder `track()` function

**Key behaviors**:

- Hover popups only appear after user interacts (mousedown/wheel/touch)
- Popup hover delays prevent flickering (150ms timeout)
- Map labels localized based on `article.language`
- Events and POIs skip bbox animation, only center on point

## Framework-Agnostic Status

✅ **Already framework-agnostic**:

- All React hooks are standard (`useState`, `useEffect`, `useRef`)
- No Next.js-specific APIs (no `next/router`, `next/link`, `next/image`)
- No server components or server actions
- No Next.js data fetching (no `getServerSideProps`, etc.)
- MapLibre GL is framework-agnostic

⚠️ **Needs removal**:

- `"use client"` directives (4 files)
- Import paths for types (simple find/replace)

🔧 **Needs externalization** (best practice, not required):

- MapTiler API keys and style IDs
- GeoJSON file paths (could make configurable)
- Icon paths (could make configurable)

## Testing Checklist

After migration, verify each component:

### All Components

- [ ] MapLibre CSS loads correctly
- [ ] Public assets (`/gis/` and `/icons/`) resolve
- [ ] Popup styles render correctly
- [ ] No console errors about missing modules

### MappingDynamic

- [ ] Map renders immediately at correct size
- [ ] Clusters appear and show correct counts
- [ ] Clicking cluster zooms to expansion
- [ ] Highlighted location shows custom pin
- [ ] Permanent popup appears for highlighted location
- [ ] Bbox animation works (for place/POI articles)
- [ ] Hover popups appear after interaction
- [ ] Map localizes labels based on article language

### MappingStaticToDynamic

- [ ] Static image loads with correct bbox
- [ ] Overlay shows "Click to view interactive map"
- [ ] Clicking switches to interactive mode
- [ ] Interactive map then behaves like MappingDynamic

### MappingStaticToPopup

- [ ] Static image loads with correct bbox
- [ ] Overlay shows "Click to open map"
- [ ] Clicking opens modal at correct dimensions
- [ ] Modal renders interactive map
- [ ] Close button works and removes map
- [ ] Modal backdrop (black/60% opacity) renders

## Gotchas and Edge Cases

### 1. MapCommon Function Signature Mismatch

```41:app/Mapping/MapCommon.ts
export function wireCommonMap(map: maplibregl.Map, article: Article, place_id: string, article_type: string) {
```

The function expects 4 parameters, but the three component files only pass 3:

```20:app/Mapping/MappingDynamic.tsx
    wireCommonMap(map, article, place_id);
```

The `article_type` parameter is used in MapCommon line 349 to determine bbox behavior. **You must update all three component files** to pass this parameter, or update MapCommon to extract it from `article.articleType`.

### 2. Hardcoded Tracking Function

```410:413:app/Mapping/MapCommon.ts
    function track(data: Record<string, unknown>) {
      // Placeholder tracking function
      // console.log("Map Interaction Track:", data);
    }
```

This is a placeholder. If your target app has analytics, replace this with your actual tracking implementation.

### 3. Document Event Listeners

```234:258:app/Mapping/MapCommon.ts
  document.addEventListener("mouseover", (e) => {
    if ((e.target as HTMLElement).closest(".popup-card")) {
      isOverPopup = true;
    }

    const card = (e.target as HTMLElement).closest(".popup-card") as HTMLElement | null;
    if (!card) return;
    popupHoverStart = Date.now();
    popupHoverMeta = getPopupMeta(card);

    track({
      name: "popup_hover_enter",
      ts: popupHoverStart,
      featureTitle: popupHoverMeta.title,
      featureUrl: popupHoverMeta.url,
    });
  });

  document.addEventListener("mouseout", (e) => {
    if ((e.target as HTMLElement).closest(".popup-card")) {
      isOverPopup = false;
      schedulePopupClose();
    }
  popupHoverMeta = {};
});
```

These global event listeners are added every time a map is created but never removed. This creates a memory leak if maps are frequently mounted/unmounted. Consider:

- Moving these to the component level with cleanup in `useEffect` return
- Using a singleton pattern to ensure they're only added once
- Properly removing listeners when map is destroyed

### 4. GeoJSON Caching

```22:24:app/Mapping/MapCommon.ts
let ebCache: { fc: EBFC; byPlaceId: Map<string, EBFeature> } | null = null;

async function loadEbIndex(): Promise<{ fc: EBFC; byPlaceId: Map<string, EBFeature> }> {
```

The GeoJSON is cached in a module-level variable, which is good for performance. If you need to update the data at runtime, you'll need to add a cache-busting mechanism.

### 5. Tailwind Classes in Components

All three components use Tailwind utility classes for styling. Since your target app also uses Tailwind, this will work seamlessly. Just ensure your Tailwind config includes these component files in its content paths:

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './src/components/mapping/**/*.{ts,tsx}',
    // ... other paths
  ],
};
```

## Summary

**Answer to your question**: No, the React components do NOT need significant modifications to be framework-agnostic. They already are! The only Next.js-specific element is the `"use client"` directive, which is simply a comment for Next.js's compiler and can be deleted.

**The migration is straightforward**:

1. Delete `"use client"` (4 files)
2. Update type imports (4 files)
3. Fix `wireCommonMap` parameter mismatch (3 files + 1 function)
4. Copy assets and styles
5. Externalize config values
6. Test thoroughly

The components use only standard React hooks and MapLibre GL, both of which work identically in Next.js, Webpack, Vite, or any other React environment.
