## **Project Overview**

**EB Dynamic Mapping Component** is a Next.js 15 web application that displays an interactive article browsing experience with integrated geographic mapping capabilities. It's essentially an encyclopedia-style website where articles about geographic locations, places, points of interest (POIs), and events are enriched with interactive maps.

## **Core Architecture**

### **Tech Stack**
- **Framework**: Next.js 15 (React 19) with TypeScript
- **Mapping**: MapLibre GL for interactive maps
- **Styling**: Tailwind CSS 4
- **Database**: PostgreSQL with pg library
- **Geospatial**: Uses GeoJSON data format
- **Map Tiles**: MapTiler API for base maps

### **Key Components**

```mermaid
graph LR
    HomePage[Home Page] --> ArticleCard[Article Cards]
    ArticleCard --> ArticlePage[Article Detail Page]
    ArticlePage --> Mapping[Mapping Router]
    Mapping --> MappingDynamic[Interactive Map]
    Mapping --> MappingStaticToDynamic[Static Preview → Interactive]
    Mapping --> MappingStaticToPopup[Static → Modal Popup]
    MappingDynamic --> MapCommon[Shared Map Logic]
    MappingStaticToDynamic --> MapCommon
    MappingStaticToPopup --> MapCommon
    MapCommon --> GeoJSON[GeoJSON Data Source]
    MapCommon --> MapTiler[MapTiler API]
```

## **Application Flow**

1. **Homepage** (`app/page.tsx`): Displays a list of article cards from a hardcoded dataset
2. **Article Cards** (`app/articlecard.tsx`): Preview cards linking to full articles
3. **Article Detail Pages** (`app/articles/[place_id]/page.tsx`): Dynamic routes showing article content with embedded maps
4. **Map Rendering** (`app/mapping.tsx`): Routes to one of three map visualization types based on article configuration

## **Three Map Interaction Types**

The application supports three distinct map experiences:

### 1. **Interactive (`MappingDynamic.tsx`)**
- Fully interactive map loads immediately
- Users can pan, zoom, and explore
- Shows clustering for nearby locations
- Hover popups on markers

### 2. **Static Preview to Dynamic (`MappingStaticToDynamic.tsx`)**
- Initially displays a static PNG image from MapTiler
- On click, loads the full interactive map
- Performance optimization for initial page load

### 3. **Static to Popup Modal (`MappingStaticToPopup.tsx`)**
- Shows static preview initially
- Opens a full-screen modal with interactive map on click
- Best for mobile or space-constrained layouts

## **Map Features (`MapCommon.ts`)**

The shared mapping logic provides:

- **Multi-language support**: Dynamically switches map labels based on article language (English, Portuguese, Spanish)
- **Different map styles**: Separate styling for India-origin vs default locations
- **Clustering**: Aggregates nearby points at lower zoom levels
- **Custom markers**: Brand pin for highlighted location
- **Hover popups**: Shows article title and "Read Article" link on marker hover
- **Initial animation**: Smooth easing to fit map bounds or center on location
- **Interaction tracking**: Placeholder analytics tracking for pan, zoom, and hover events
- **GeoJSON data loading**: Fetches location data from `/gis/eb_locations_mendel.geojson`
- **Smart bbox handling**: Fits map to bounding box for regions (not points)

## **Data Model**

### **Article Interface** (`app/data/articles.ts`)
```typescript
{
  id: string
  place_id?: string            // Google Places ID
  articleType: "place" | "event" | "poi"
  origin: "india" | "default"  // Determines map style
  size?: "large" | "small"     // Map display size
  title: string
  language: string             // For map label localization
  type: "interactive" | "static-preview" | "popup"
  hasMap: boolean
  lnglat: [number, number]     // Coordinates
  bbox: [[number, number], [number, number]]  // Bounding box
  excerpt: string
  content: string
  url: string                  // Link to Britannica article
}
```

### **GeoJSON Features**
Contains points with properties:
- `place_id`: Google Places identifier
- `title`: Location name
- `url`: Article URL
- `bbox`: Bounding box for regions
- Clustering enabled for performance

## **Database Integration**

- **PostgreSQL**: Configured via environment variables
- **API Route** (`app/api/getLocation/route.ts`): POST endpoint to fetch location data by `uniqueid`
- **Python Script** (`scripts/eb_points.py`): Exports PostgreSQL geometries to GeoJSON using GeoPandas
- **Table**: `update_map_location` contains title, geometry, place_id, URL, display settings

## **Data Processing Pipeline**

The project includes Python scripts for data preparation:

1. **`eb_points.py`**: Exports locations from PostgreSQL to GeoJSON format
2. **`get_geocode_gm.py`**: Likely geocodes addresses via Google Maps API
3. **`get_places_gm.py`**: Fetches place details from Google Places API

CSV files track mappings between:
- Britannica article URLs → Google Place IDs
- Location names → coordinates
- Dynamic vs static display preferences

## **Styling Approach**

- **Tailwind CSS**: Utility-first styling throughout
- **Custom CSS**: MapLibre popup styling with Google Maps-inspired shadows
- **Responsive**: Map sizes adapt based on `article.size` property
- **Dark mode support**: CSS variables configured for theme switching

## **Key Technical Decisions**

1. **Static data**: Articles are hardcoded in TypeScript (not database-driven in production)
2. **MapTiler**: Uses commercial map tiles (API key present in code)
3. **Client-side rendering**: All map components use "use client" directive
4. **Performance**: Static map images reduce initial load, upgrade to interactive on demand
5. **Geospatial clustering**: Improves performance when displaying many markers
6. **Hover-based popups**: Requires user interaction before enabling to avoid accidental triggers

## **Current Dataset**

The application contains **36 hardcoded articles** covering diverse locations:
- Famous landmarks (Eiffel Tower, Sydney Harbour Bridge)
- Geographic regions (Colorado, Nile River, Amazon Rainforest)
- Cities (Chicago, New Delhi)
- Museums and cultural sites (Field Museum, Red Square)
- Natural features (Kilimanjaro, Loch Ness, Langjökull glacier)
- Historical events (American Airlines Flight 191)
