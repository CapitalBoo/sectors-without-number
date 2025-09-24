## Selectors

Memoized selectors under `src/store/selectors/*` expose read-only derived state. They are created with `reselect` and custom deep-equal helpers.

Key selectors (non-exhaustive):

### base.selectors.js

- `userModelSelector(state)`
- `isLoggedInSelector(state)`
- `userModelLocaleSelector(state)`
- `isUserEditModalOpenSelector(state)`
- `isInitializedSelector(state)`
- `userUidSelector(state)`
- `userFormSelector(state)`
- `userLocaleSelector(state)`
- `entitySelector(state)`
- `sectorSelector(state)`
- `currentSectorSelector(state)`
- `currentEntityTypeSelector(state)`
- `currentEntitySelector(state)`
- `lastOverviewEntitySelector(state)`
- `savedSectorSelector(state)`
- `shareSectorSelector(state)`
- `isSharedSectorSelector(state)`
- `configurationSelector(state)`
- `holdKeySelector(state)`
- `hoverKeySelector(state)`
- `renderSectorSelector(state)`
- `topLevelKeySelector(state)`
- `syncLockSelector(state)`
- `exportTypeSelector(state)`
- `isExportOpenSelector(state)`
- `isSectorExpansionOpenSelector(state)`
- `isPrintingSelector(state)`
- `fetchedSectorSelector(state)`
- `playerViewSelector(state)`
- `sidebarEditSelector(state)`
- `isSidebarEditActiveSelector(state)`
- `sidebarEditEntitySelector(state)`
- `sidebarEditChildrenSelector(state)`
- `routerLocationSelector(state)`
- `navigationRoutesSelector(state)`
- `navigationSettingsSelector(state)`
- `navigationSettingsRouteSelector(state)`
- `isHelpOpenSelector(state)`
- `navigationSyncLockSelector(state)`
- `routeLocatorSelector(state)`
- `layersSelector(state)`
- `layerFormSelector(state)`
- `layerIsEditingSelector(state)`
- `layerRegionFormSelector(state)`
- `layerColorPickerSelector(state)`
- `layerRegionPaintSelector(state)`
- `factionsSelector(state)`
- `factionFormSelector(state)`
- `factionIsCreatingSelector(state)`
- `settingsSelector(state)`
- `settingsShowNumberOfChildren(state)`
- `settingsShowEntityName(state)`
- `settingsShowCoordinates(state)`
- `customTagSelector(state)`
- `isCustomTagModalOpenSelector(state)`

### entity.selectors.js

Examples:
- `getSavedEntities`
- `getAllTopLevelEntities`
- `getCurrentTopLevelEntities`
- `topLevelEntityModalOpen`
- `getCurrentEntities`
- `getExportEntities`
- `getCurrentSector`
- `sectorDoesNotExist`
- `getMapLock`
- `getSectorLayers`
- `getCurrentEntity`
- `getEntityAttributes`
- `getActiveEntityKey`
- `getCurrentEntityType`
- `getCurrentEntityId`
- `getCurrentEntityChildren`
- `getEmptyHexKeys`
- `isAncestorHidden`
- `isCurrentOrAncestorHidden`
- `getEntityChildren`
- `getEntityNeighbors`
- `getPrintableEntities`

### sector.selectors.js

- `getUserSectors`
- `isCurrentSectorSaved`
- `isCurrentSectorFetched`
- `isSharedSector`
- `isViewingSharedSector`
- `currentSectorIsLoading`

### navigation.selectors.js

- `getCurrentSectorNavigation`
- `getCurrentNavigationWithSettings`

### faction.selectors.js

- `currentFormHitPoints`
- `currentSectorFactions`
- `currentSectorFactionTable`
- `currentFaction`
- `currentFactionAttributes`
- `currentFactionAssets`
- `isValidFactionForm`
- `factionLayerHexes`

### tag.selectors.js

- `getUsersCustomTags`
- `getTagsForCurrentEntity`

### layer.selectors.js

- `isValidLayerForm`
- `currentSectorLayers`
- `currentLayer`
- `activeLayers`
- `currentPaintRegion`
- `visibleLayers`
- `visibleLayerHexes`
- `visibleLayerHexColors`
- `hexLayerNameMapping`

Usage:
```javascript
import { getCurrentEntities } from 'store/selectors/entity.selectors';

const entities = getCurrentEntities(store.getState());
```

