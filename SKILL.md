---
name: swiftui-ipad-editor-adaptation
description: "Adapt a stateful SwiftUI editor from iPhone to iPad without duplicating business logic or regressing the compact layout. Use when adding iPad sidebars, regular-width workspaces, or adaptive presentation."
---

# SwiftUI iPad Editor Adaptation

Adapt presentation, not product behavior. The iPad editor should expose the same projects, imports, persistence, feature gates, selection, and export actions as iPhone; only the placement and chrome change.

## Architecture

- Construct one business root and create each mode/domain state exactly once. Do not create an iPad-specific root, store, restore path, or export path.
- Keep compact and regular workspace trees separate at one explicit presentation boundary, for example `compactWorkspace` and `ipadWorkspace`. Share domain actions and small visual primitives below that boundary, but do not put iPad-only layout modifiers deep inside the compact tree.
- Put shared regular-width chrome in an adaptive presentation layer: sidebar shell, header, modal style, and spacing metrics belong there rather than in individual feature views.
- Treat platform idiom and available window width as separate questions. An iPad may have a narrow Stage Manager or split-view window. Choose the sidebar layout from live `GeometryReader` container width (or size class), not `UIDevice.current.userInterfaceIdiom` alone.
- Define the regular-width threshold as `minimum sidebar width + minimum workspace width`, and use the same constants for the root policy and sidebar measurement. This guarantees the selected layout can satisfy its own constraints.
- Inject the resulting compact/regular presentation through a SwiftUI environment value so every editor and the mode selector use one live decision. Do not repeat the idiom check in each feature view.

## Sidebar and modal state

Use separate state for persistent sidebar content and transient modal presentation.

- Sidebar controls update the sidebar destination only.
- Project library, export, canvas-size, paywall, share, and other focused flows present as modals.
- Presenting or dismissing a modal must not clear, reset, or replace the visible sidebar page.
- Classify every destination once as `sidebar` or `modal`, then route it through one presentation helper. This prevents a control page from accidentally appearing twice or disappearing when another sheet closes.
- When a resize crosses the presentation threshold, migrate the current sidebar destination into the compact sheet state, or migrate a sidebar-class compact sheet into sidebar state. Leave true modal destinations alone. This preserves a user's editing context through Stage Manager and Split View resize.

For sidebar headers, use a consistent contract: Back is leading; Reset, Remove, and other utilities are trailing. Put shared header spacing and button treatment in the shell, not in individual panels.

## Layout

- Derive sidebar width from the current container size and reserve a real minimum canvas/workspace width. Clamp the result rather than relying on a fixed iPad width.
- Let content panels own their internal insets. Avoid adding a second shell-level inset around horizontally scrolling chips or grids; it produces a conspicuous trailing gap on iPad.
- Keep modal sizing presentation-specific: iPad can use centered/form-style flows while compact devices use appropriate detents. The destination view and its action closures should remain the same.
- Give the canvas a named coordinate space shared by its iPhone and iPad presentation paths, so gesture and overlay math do not silently change with the shell.

## Safe implementation order

1. Identify the existing domain owner and keep it intact.
2. Extract or add only the adaptive shell and presentation routing.
3. Split compact and regular workspace layout trees at the shell boundary.
4. Add dedicated sidebar state and destination classification.
5. Move an existing control panel inline without rewriting its behavior.
6. Add the next panel only after the first path preserves restore, modal handoff, and gestures.

Do not mix this work with persistence migrations, renderer changes, feature gating, or gesture rewrites unless those changes are independently required.

## Verification

At minimum, verify on compact and iPad presentations:

- cold launch and project restore;
- switching every editor/mode and sidebar page;
- opening and closing Projects, Export, Canvas Size, and paywall while a sidebar page remains visible;
- import, edit, undo/redo if present, and export;
- portrait, landscape, and a constrained iPad window if the app supports multiwindow/Stage Manager;
- the exact regular-width threshold and one point below it, using a pure layout-policy unit test;
- canvas gestures and overlay hit testing; and
- snapshot or focused tests for pure routing/width policy where practical.

Compare compact behavior to an approved pre-iPad baseline before merging. If a regression is caused by the regular layout, isolate it at the presentation boundary instead of adding iPad conditions to domain behavior.
