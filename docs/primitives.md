## UI Primitives

Low-level reusable components under `src/primitives/`.

### Containers

- `container/absolute-container`: Positioned container (forwardRef)
- `container/content-container`: Main content wrapper
- `container/flex-container`: Flex layout helper
- `container/sidebar-container`: Sidebar layout with title, actions, footer
- `container/sub-container`: Nested container

Example:
```jsx
import Flex from 'primitives/container/flex-container';

<Flex justifyContent="space-between" alignItems="center">...</Flex>
```

### Form

- `form/checkbox`
- `form/color-picker`
- `form/deletable-row`
- `form/dropdown`
- `form/icon-input`
- `form/input`
- `form/label`
- `form/labeled-input`

Example:
```jsx
import Input from 'primitives/form/input';

<Input type="text" value={name} onChange={e=>setName(e.target.value)} />
```

### Modal

- `modal/modal`: Basic modal wrapper
- `modal/confirm-modal`: Confirm dialog, wrapped with `injectIntl`

### Text

- `text/header`
- `text/section-header`
- `text/action-header`

### Other

- `other/basic-link`
- `other/button`
- `other/button-link`
- `other/collapsible-table`
- `other/color-swatch`
- `other/item-row`
- `other/labeled-item`
- `other/link-icon`
- `other/link-row`
- `other/save-footer`
- `other/spinner`
- `other/table`

Most primitives define PropTypes for their props; check each `index.js` for details.

