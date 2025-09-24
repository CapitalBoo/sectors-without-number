## Utilities

Public utilities are exported from files under `src/utils/`.

### src/utils/common.js

- `createId(): string`
  - Generates a 20-character random ID via Chance.
- `coordinateKey(x: number, y: number): string`
  - Produces a 4-char key (00-based) for grid coordinates. Assumes values < 100.
- `coordinatesFromKey(key: string): { x: number|null, y: number|null }`
  - Parses a coordinate key back into 1-based `x`, `y`.
- `allSectorCoordinates(width: number, height: number): Array<{x:number,y:number}>`
- `allSectorKeys(width: number, height: number): string[]`
- `removeDiacritics(str: string): string`
  - Strips diacritics using a precomputed map.
- `sortByKey(key: string, stripDiatrics = false): (a,b)=>number`
- `toCommaArray(element: string, i: number): string`
- `isValidColor(hex: string): boolean`

Example:
```javascript
import { coordinateKey, coordinatesFromKey } from 'utils/common';

const key = coordinateKey(12, 7); // "1106"
const { x, y } = coordinatesFromKey(key); // { x: 12, y: 7 }
```

### src/utils/export.js

- `generateCSV(table: any[][]): string`
- `createCSVDownload(csvContent: string, fileName = 'data'): void`
- `createImageDownlaod(canvasId: string): void`
- `createJSONDownload(json: object, fileName = 'data'): void`

Example:
```javascript
import { generateCSV, createCSVDownload } from 'utils/export';

const csv = generateCSV([["Name","Type"],["A","planet"]]);
createCSVDownload(csv, 'entities');
```

### src/utils/effects.js (React Hooks)

- `useResize(cb: () => void): void`
- `useDimensions(): { width: number, height: number }`
- `useIsMobile(): boolean` – true if width <= 700
- `usePrevious<T>(value: T): T | undefined`

Example:
```javascript
import { useIsMobile, useDimensions } from 'utils/effects';

const isMobile = useIsMobile();
const { width, height } = useDimensions();
```

### src/utils/canvas-helpers.js

- `distanceBetween(a: {x:number,y:number}, b: {x:number,y:number}): number`
- `getHoveredHex({ x, y, hexes }): string|undefined`
  - Expects `hexes` with `xOffset`, `yOffset`, `width`, `height`, `hexKey`, `highlighted`.
- `getPixelRatio(): number`

### src/utils/name-generator.js

- `generateName(chance?: Chance): string`
- `generateSectorName(chance?: Chance): string`
- `generateBlackHoleName(chance?: Chance): string`
- `generateAsteroidBeltName(chance?: Chance): string`
- `generateStationName(chance?: Chance): string`
- `generateMineName(chance?: Chance): string`

Example:
```javascript
import { generateSectorName } from 'utils/name-generator';

console.log(generateSectorName()); // e.g. "Aelion Epsilon"
```

### src/utils/hex/common.js

Geometry helpers for odd-q vertical hex grids (per redblobgames).

- `toWidth(height: number): number`
- `toHeight(width: number): number`
- `getTotalHeight(hexHeight: number, rows: number): number`
- `getHexHeight(totalHeight: number, rows: number): number`
- `getRows(totalHeight: number, hexHeight: number): number`
- `getTotalWidth(hexWidth: number, columns: number): number`
- `getHexWidth(totalWidth: number, columns: number): number`
- `getColumns(totalWidth: number, hexWidth: number): number`
- `areNeighbors(a: {x:number,y:number}, b: {x:number,y:number}): boolean`
- `getHexPoints({ width, xOffset, yOffset }): Array<{x:number,y:number}>`

