# BanglaBloomers Design Guidelines

## Design Approach
**Hybrid Reference-Based Approach** drawing inspiration from:
- **NASA Earthdata/Worldview** for scientific data visualization clarity
- **Google Earth Engine** for geospatial interface patterns  
- **Weather.com/Windy** for climate data presentation
- **iNaturalist** for citizen science engagement

This platform balances scientific rigor with accessible, engaging design to encourage citizen participation in environmental monitoring.

## Core Design Elements

### A. Color Palette

**Light Mode:**
- Primary: 142 71% 45% (Forest Green - earth observation, nature)
- Secondary: 158 64% 52% (Teal - water, growth)
- Accent: 32 95% 44% (Bloom Orange - flowering events, alerts)
- Background: 0 0% 100% (Clean white)
- Surface: 142 20% 96% (Subtle green tint)
- Text Primary: 142 25% 15%
- Text Secondary: 142 15% 40%

**Dark Mode:**
- Primary: 142 60% 55%
- Secondary: 158 55% 48%
- Accent: 32 90% 50%
- Background: 142 15% 8%
- Surface: 142 15% 12%
- Text Primary: 142 10% 95%
- Text Secondary: 142 10% 70%

**Data Visualization Colors:**
- NDVI Scale: Red (0 0% 45%) → Yellow (48 100% 50%) → Green (120 73% 45%)
- Bloom Probability: Cool blues to warm oranges
- Climate Zones: Distinct categorical colors with good contrast

### B. Typography

**Font Families:**
- Primary: 'Inter' (Google Fonts) - clean, modern, excellent for data
- Monospace: 'JetBrains Mono' - for coordinates, data values

**Hierarchy:**
- Hero Headline: text-5xl md:text-6xl lg:text-7xl font-bold
- Section Headers: text-3xl md:text-4xl font-bold
- Card Titles: text-xl font-semibold
- Body Text: text-base font-normal
- Data Labels: text-sm font-medium
- Captions: text-xs font-normal

### C. Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 8, 12, 16, 20 for consistency
- Component padding: p-4 to p-8
- Section spacing: py-16 to py-24
- Card gaps: gap-4 to gap-8
- Grid gaps: gap-6

**Container Widths:**
- Full-width map sections: w-full
- Content sections: max-w-7xl mx-auto
- Dashboard cards: max-w-6xl
- Forms: max-w-2xl

### D. Component Library

**Navigation:**
- Fixed header with glass morphism effect (backdrop-blur-md bg-white/80 dark:bg-gray-900/80)
- Logo with Bangladesh map iconography + NASA partnership badge
- Main nav links: Home, Live Map, Predictions, Historical Data, Contribute, About
- Mobile: Hamburger menu with slide-out drawer

**Hero Section:**
- Full-width hero with layered design (h-[600px] to h-[700px])
- Background: Subtle animated gradient mesh reflecting NDVI color scale
- Hero image: Satellite view of Bangladesh with NDVI overlay (70% opacity blend)
- Headline emphasizing "Track Plant Blooms Across Bangladesh with NASA Data"
- CTA buttons: "Explore Live Map" (primary) + "View Predictions" (outline with blur)
- Live stats ticker: Current bloom zones, active observations, data freshness

**Interactive Map Section:**
- Full-width Leaflet/Mapbox map (h-[600px] to h-[800px])
- Control panel overlay (top-right): Layer toggles for NDVI, True Color, Climate, Soil Moisture
- Legend panel (bottom-left): Color scales for active data layers
- Location search bar (top-left) with autocomplete for Bangladesh regions
- Clickable markers for citizen observations with popup cards
- Zoom controls and region boundary overlays

**Dashboard Cards:**
- Grid layout: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Cards with subtle borders, rounded-xl, and hover lift (hover:shadow-lg transition)
- Each card contains: Icon, metric value (large), label, trend indicator (arrow + percentage)
- Climate metrics: Temperature, rainfall, humidity with mini line charts
- Bloom probability gauge: Circular progress indicator

**Data Visualization:**
- Historical trends: Line charts using Chart.js with smooth curves
- Bloom calendar: Heatmap grid showing bloom intensity by month/region
- NDVI Timeline: Area chart showing vegetation health over time
- Comparison view: Side-by-side satellite imagery slider (before/after)

**Citizen Observation Form:**
- Two-column layout on desktop: Form fields (left) + Map preview (right)
- Fields: Location picker (map click), bloom type dropdown, photos upload, notes textarea
- Photo upload zone with drag-and-drop, thumbnail previews
- Validation with inline feedback
- Success state with observation ID and map location confirmation

**Tables:**
- Observation history table with sortable columns: Date, Location, Type, Status
- Sticky header on scroll
- Row hover states with subtle background change
- Pagination controls

### E. Imagery Strategy

**Hero Image:** 
Satellite composite image of Bangladesh showing NDVI data overlay with visible river systems and distinct green vegetation zones. Image should showcase the beauty of Earth observation data while being informative. Layer a subtle gradient overlay (linear-gradient from transparent to background color) for text readability.

**Section Images:**
- "How It Works" section: Isometric illustration of satellite → data → bloom prediction workflow
- "About NASA Data" section: Actual MODIS imagery showcasing seasonal bloom patterns
- Citizen observation cards: User-submitted bloom photos (when available, placeholder botanical illustrations otherwise)
- Background patterns: Subtle topographic lines or contour map patterns as section dividers

### F. Interactions

**Minimal Animations:**
- Page transitions: Simple fade-in
- Map interactions: Smooth zoom/pan only
- Data loading: Skeleton screens with pulse animation
- Form validation: Shake animation on error
- Success states: Subtle scale-up with checkmark icon
- Hover states: Shadow lift on cards, slight scale on buttons (scale-105)

**NO autoplay animations, parallax effects, or scroll-triggered animations** - data clarity is paramount.

### G. Responsive Breakpoints

- Mobile (< 768px): Single column, stacked map controls, collapsible sections
- Tablet (768px - 1024px): Two-column grids, side-by-side comparisons
- Desktop (> 1024px): Three-column grids, full dashboard layout

### H. Data Presentation Principles

- Always show data source and freshness timestamp
- Use ISO 8601 format for dates
- Include units for all measurements
- Provide context (e.g., "Above average for this season")
- Error states with clear messaging and retry options
- Loading states for async NASA API data fetching

This design creates a professional, NASA-quality platform that makes complex satellite data accessible while encouraging citizen participation through clear, engaging interfaces.