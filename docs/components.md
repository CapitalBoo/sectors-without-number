## Components

Top-level and domain components live in `src/components/`. Many files export React components via `export default` and are wrapped with `react-intl` or `react-redux` HOCs. PropTypes are defined inline for most.

This document summarizes purpose and props of the most important ones with example usage. For full prop lists, see inline `propTypes` in each file.

### AppWrapper (`src/components/app-wrapper/app-wrapper.js`)

- Wraps the application layout and routes; used by `src/index.js`.

Example:
```jsx
import AppWrapper from 'components/app-wrapper';

// Rendered by index.js inside Router
```

### Home (`src/components/home/home.js`)

- Landing page showing featured and saved sectors.

### Configure (`src/components/configure/configure.js`)

- Sector configuration UI.

### Changelog (`src/components/changelog/changelog.js`)

- Displays changelog data from `src/changelog.json`.

### GameRoutes (`src/components/game-routes/routes.js`)

- Switches between views for sector, overview, and elements.

### HexMap (`src/components/hex-map/hex-map.js`)

- Renders the interactive hex sector map.

### SectorMap (`src/components/sector-map/sector-map.js`)

- Orchestrates map rendering and state.

### FloatingToolbar (`src/components/floating-toolbar/floating-toolbar.js`)

Props (selected):
- `sectorId: string`
- `mapLocked: boolean`
- `toggleMapLock(): void`
- `playerView: boolean`
- `togglePlayerView(): void`
- `layers: object`
- `sectorLayers: object`
- `toggleLayer(name: string): void`
- `isSharedSector: boolean`
- `isShared: boolean`
- `isSaved: boolean`
- `redirectToHome(): void`

Example:
```jsx
<FloatingToolbar sectorId={id} mapLocked={false} toggleMapLock={()=>{}} ... />
```

### ExportModal (`src/components/export-modal/export-modal.js`)

Props (selected):
- `customTags: object`
- `isExportOpen: boolean`
- `exportType: string`
- `closeExport(): void`
- `startPrint(): void`
- `setEntityExport(): void`
- `sector: { name?: string }`

### Faction components

- `faction-form/faction-form.js`: Create/edit factions
- `faction-form/faction-asset-form.js`: Edit a faction asset
- `faction-sidebar/*`: Display faction attributes and assets
- `faction-table/faction-table.js`: Table of factions

### Sidebar components

- `sidebar/*`: Container and layout
- `sidebar-entities/*`: Per-entity sidebars (navigation, note, layer, default)
- `sidebar-actions/*`: Action panels per entity context

### Overview and Printables

- `overview-list/*`, `overview-table/*`: Summaries of sector contents
- `printables/*`: Printable map and expanded/condensed formats

For additional components, open the `index.js` files throughout `src/components/**` which re-export the main component for each folder.

