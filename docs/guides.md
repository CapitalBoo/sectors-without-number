## Guides and Workflows

### Generate a New Sector

1. Use UI on `/configure` to set rows, columns, and options.
2. Generate sector; entities are created in memory.
3. Save sector to Firestore:

```javascript
import { saveEntities } from 'utils/entity';

const result = await saveEntities({
  state: store.getState(),
  updated: undefined,
  created: generatedEntities,
  deleted: undefined,
  entities: currentEntities,
}, intl);

if (result?.mapping) {
  // map temporary IDs to permanent Firestore IDs
}
```

### Update Entities in a Saved Sector

```javascript
import { saveEntities, mergeEntityUpdates } from 'utils/entity';

const updates = mergeEntityUpdates(currentStateEntities, {
  planet: {
    planetId: { name: 'Auriga Prime' },
  },
});

await saveEntities({ state, updated: updates }, intl);
```

### Delete a Sector

```javascript
import { deleteEntities as deleteEntitiesApi } from 'store/api/entity';

// Or via high-level helper, if current entity is a sector
import { deleteEntities } from 'utils/entity';

await deleteEntities({ state, deleted }, intl);
```

### Export Data

```javascript
import { generateCSV, createCSVDownload, createJSONDownload } from 'utils/export';

const csv = generateCSV([["Name","Type"],["Auriga","planet"]]);
createCSVDownload(csv, 'sector');
createJSONDownload(entities, 'sector');
```

### Geometry Helpers

```javascript
import { areNeighbors, getHexPoints } from 'utils/hex/common';

const adjacent = areNeighbors({x:3,y:4},{x:4,y:4}); // boolean
const points = getHexPoints({ width: 30, xOffset: 100, yOffset: 80 });
```

