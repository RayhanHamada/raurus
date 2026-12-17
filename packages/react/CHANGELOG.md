# @raurus/react

## 0.1.0

### Minor Changes

- [#4](https://github.com/RayhanHamada/raurus/pull/4) [`7c7fe71`](https://github.com/RayhanHamada/raurus/commit/7c7fe7150327832aa2c3553e44290f536e704b47) Thanks [@RayhanHamada](https://github.com/RayhanHamada)! - Add an edit-mode drawer that mirrors the selected placeholder with type-specific forms (rich text, image import with preview, and link inputs). Place the drawer opposite the selected element, add `onPlaceholderChange`/`resolveImage` hooks, expose `subscribePlaceholders`, and derive a `RaurusDrawer` React component.

- [#4](https://github.com/RayhanHamada/raurus/pull/4) [`61cc7ad`](https://github.com/RayhanHamada/raurus/commit/61cc7add3bde41001a168262fcd0fc36418a0c11) Thanks [@RayhanHamada](https://github.com/RayhanHamada)! - Add `@raurus/react`, deriving `RaurusProvider`, `RaurusEditable`, `RaurusIdTooltip`, and `useRaurus` from the `raurus` primitive exported by `@raurus/core-ui`. Export the primitive's `EditableProps`, `RaurusApi`, and `RaurusState` types from core-ui, forward `@raurus/core-ui/style.css` as `@raurus/react/style.css`, add React Storybook setup, and configure React formatting and linting overrides at the workspace root.

### Patch Changes

- Updated dependencies [[`7c7fe71`](https://github.com/RayhanHamada/raurus/commit/7c7fe7150327832aa2c3553e44290f536e704b47), [`61cc7ad`](https://github.com/RayhanHamada/raurus/commit/61cc7add3bde41001a168262fcd0fc36418a0c11)]:
  - @raurus/core-ui@0.1.0
