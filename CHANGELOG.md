# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## 2026-12-09

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`neo_sdui` - `v0.2.0`](#neo_sdui---v020)
 - [`neo_sdui_syntax` - `v0.1.1`](#neo_sdui_syntax---v011)
 - [`neo_sdui_media` - `v0.1.1`](#neo_sdui_media---v011)

---

#### `neo_sdui` - `v0.2.0`

 - See packages/neo_sdui/CHANGELOG.md: themed MCP guide styles, accordion block, step link rows, inline caption links, and the default look changes listed there.

#### `neo_sdui_syntax` - `v0.1.1`

 - **FIX**(neo_sdui_syntax): render code on the themed code surface (needs core `neo_sdui-v0.2.0` for `neoCodeSurface`).
 - **FIX**(neo_sdui_syntax): keep the language badge inside the code box.

#### `neo_sdui_media` - `v0.1.1`

 - Core ref moved to `neo_sdui-v0.2.0` so it resolves alongside `neo_sdui_syntax`.

## 2026-08-29

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`neo_sdui` - `v0.1.0`](#neo_sdui---v010)

---

#### `neo_sdui` - `v0.1.0`

 - **REFACTOR**(neo_sdui): share the numbered step row between bare and R8 paths.
 - **REFACTOR**(figwire): single role registry + base escape hatch.
 - **REFACTOR**(repo): restructure into melos monorepo, move core to packages/neo_sdui.
 - **FIX**(review): harden shape role + ratioOr; expand coverage.
 - **FIX**(review): guard carded step path (R8); doc new card/group arrangements.
 - **FIX**(blocks): route wire values through guarded reads.
 - **FIX**(neo_sdui): swap-fade the pinned tab content like the box form.
 - **FIX**(neo_sdui): match the callout to the figma card.
 - **FIX**(neo_sdui): give section headings the reversed emboss and strong subtitle runs.
 - **FIX**(neo_sdui): draw the brand grid as a rounded-square lattice.
 - **FIX**(neo_sdui): shrink the sparkle glyph's large star to match figma.
 - **FIX**(figwire): add the neo/ namespace segment to CDN asset URLs.
 - **FIX**(review): make registry kind authoritative.
 - **FIX**(review): emit NeoAccent for named accents, safe/unique override idents, tolerant ledger load.
 - **FIX**(review): guard CachedVideo leak + live reload; drop dead factory; hide builder.
 - **FEAT**(neo_sdui): shimmer+fade guide images in a reserved box.
 - **FEAT**(neo_sdui): match MCP guide blocks to the Figma design.
 - **FEAT**(neo_sdui): host pushed sub-views under a titled transparent app bar.
 - **FEAT**(neo_sdui): give the mcp example theme a calloutBody notch under body.
 - **FEAT**(neo_sdui): render inline mono command runs in captions.
 - **FEAT**(neo_sdui): add background + cta gradient theme roles.
 - **FEAT**(neo_sdui): draw the figma export glyph instead of Icons.ios_share.
 - **FEAT**(neo_sdui): add flat text tones and the drawn NeoSapien sparkle.
 - **FEAT**(neo_sdui): size the callout body via a themeable calloutBody role.
 - **FEAT**(figwire): render preview builds live theme in-process from ledger (U4).
 - **FEAT**(neo_sdui): host the hero command size in a commandStyle theme role.
 - **FEAT**(figwire): role ledger — batch, order-independent look accumulator (U1).
 - **FEAT**(neo_sdui): let a steps item nest child blocks and lay out horizontally.
 - **FEAT**(neo_sdui): expand theme-role look vocabulary for the guide screens.
 - **FEAT**(mcp): add other-client setup page wire json.
 - **FEAT**(figwire): wire-vocabulary validator + Figma→wire skill.
 - **FEAT**(blocks): accent text gradient — theme-owned stops.
 - **FEAT**(figwire): gate the theme on read-vs-invented, not bound-vs-unbound.
 - **FEAT**(blocks): copyable code block + step commands.
 - **FEAT**(neo_sdui): match the MCP guide's blocks to the Figma design.
 - **FEAT**(blocks): shape wire role (squircle/rounded).
 - **FEAT**(example): add MCP setup guide as neo_sdui wire document (U11).
 - **FEAT**(figwire): compile ledger to base+override theme, role-drift lint, env-gated tool (U2, U3).
 - **DOCS**(figwire): add deliverable-folder scheme + mcp example.

