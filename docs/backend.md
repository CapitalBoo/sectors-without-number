## Backend (Firebase Cloud Functions)

Two Cloud Functions are deployed under `functions/`.

### saveEntities (HTTPS Callable)

- Path: `functions/src/save-entities.js`
- Export: `module.exports = functions.https.onCall((data, context) => { ... })`
- Auth: Requires authenticated user (`context.auth`)
- Purpose: Persist a batch of generated or edited entities to Firestore. Enforces a per-user sector limit.
- Data shape:
  - `sectorId?: string` – Optional existing sector to attach new entities
  - `entities: { [entityType: string]: { [tempId: string]: Entity } }` – Entities keyed by temporary client IDs
- Returns: `{ mapping: { [clientTempId: string]: newId } }`
- Errors:
  - `failed-precondition` if unauthenticated
  - `invalid-argument` if no sector context provided
  - `permission-denied` if sector limit exceeded

Example (client):
```javascript
import Firebase from 'firebase/app';

const save = async (entities, sectorId) => {
  const callable = Firebase.functions().httpsCallable('saveEntities');
  const { data } = await callable({ sectorId, entities });
  return data.mapping; // map of tempId -> newId
};
```

### deleteSectorObjects (Firestore Trigger)

- Path: `functions/src/delete-sector-objects.js`
- Export: `module.exports = functions.firestore.document('entities/sector/entity/{sectorId}').onDelete(...)`
- Purpose: Cascade-delete related collections when a `sector` document is deleted.
- Affected paths per deleted `sectorId`:
  - `navigation/{sectorId}/routes/*`
  - `layers/{sectorId}/layer/*`
  - `factions/{sectorId}/faction/*`
- Batch size: Deletes in batches of 250 until all docs are removed.

No client invocation. This runs automatically when a sector is removed or soft-deleted logic results in document deletion.

