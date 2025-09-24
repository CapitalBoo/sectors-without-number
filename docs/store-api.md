## Store API (Firestore/Firebase helpers)

Helpers under `src/store/api/*` wrap Firebase operations. All functions return Promises.

### entity.ts (entities)

- `uploadEntities(entities, sectorId?): Promise<{ mapping?: Record<string,string> }>`
- `getSyncedSectors(uid): Promise<Record<string, any>>`
- `getSectorEntities(sectorId, uid): Promise<{ entities?: object, share?: string }>`
- `updateEntity(entityId, entityType, update): Promise<void>`
- `updateEntities(entities: Record<entityType, Record<id, update>>>): Promise<void>`
- `deleteSector(sectorId): Promise<void>`
- `deleteEntities(entities: Record<entityType, string[]>): Promise<void>`

Example:
```javascript
import { getSectorEntities, updateEntity } from 'store/api/entity';

const { entities } = await getSectorEntities('sector123', user.uid);
await updateEntity('id1', 'planet', { name: 'Auriga' });
```

### faction.js

- `createFaction(sectorId, faction): Promise<{ factionId, faction }>`
- `editFaction(sectorId, factionId, faction): Promise<{ factionId, faction }>`
- `deleteFaction(sectorId, factionId): Promise<void>`
- `getFactionData(sectorId): Promise<Record<string, any>>`

### layer.js

- `createLayer(sectorId, layer): Promise<{ layerId, layer }>`
- `updateLayer(sectorId, layerId, layer): Promise<{ layerId, layer }>`
- `updateLayers(sectorId, layers: Record<id, update>): Promise<void>`
- `deleteLayer(sectorId, layerId): Promise<void>`
- `getLayerData(sectorId): Promise<Record<string, any>>`

### navigation.js

- `createRoute(sectorId, route): Promise<{ key, route }>`
- `deleteRoute(sectorId, routeId): Promise<void>`
- `setVisibility(sectorId, routeId, isHidden): Promise<void>`
- `updateRoutes(sectorId, routes: Record<id, update>): Promise<void>`
- `getNavigationData(sectorId): Promise<Record<string, any>>`

### tag.js

- `createCustomTag(uid, tag): Promise<{ tagId, tag }>`
- `updateCustomTag(tagId, tag): Promise<{ tagId, tag }>`
- `deleteCustomTag(tagId): Promise<void>`
- `getCustomTags(uid): Promise<Record<string, any>>`

### user.js

- `getCurrentUser(): Promise<User|null>`
- `getUserData(uid): Promise<any|null>`
- `updateCurrentUser(uid, { displayName, ...rest }): Promise<any[]>`
- `doGoogleLogin(): Promise<any>`
- `doSignup(email, password): Promise<any>`
- `doLogin(email, password): Promise<any>`
- `doLogout(): Promise<void>`
- `doPasswordReset(email): Promise<void>`

