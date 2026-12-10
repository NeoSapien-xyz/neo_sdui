# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## 2026-12-10

### Changes

---

Packages with breaking changes:

 - [`neo_sdui` - `v0.2.0`](#neo_sdui---v020)

Packages with other changes:

 - [`neo_sdui_syntax` - `v0.1.1`](#neo_sdui_syntax---v011)
 - [`neo_sdui_media` - `v0.1.1`](#neo_sdui_media---v011)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `neo_sdui_media` - `v0.1.1`

---

#### `neo_sdui` - `v0.2.0`

**BREAKING** default look changes. These apply to every theme, including ones that set none of the new styles:

 - Callout titles use `panelTitle` (falls back to emphasized `body`, as before), and a `warning` callout's title now takes `theme.warning` instead of `onSurface`.
 - Card titles use `rowTitle`; the card border sits on a 1px inset.
 - A header inside a tab panel renders at the `subheading` level (falls back to `title`) instead of section size.
 - Callout lists, accordion titles and FAQ carets read their look from the theme, with the old values as defaults.

 - **REFACTOR**(neo_sdui): give leadingIcon a colour override. ([8c8e647c](https://github.com/NeoSapien-xyz/neo_sdui/commit/8c8e647cf0ef01ab84d4962a8c18c04d4eb72d60))
 - **FIX**(neo_sdui): address pr review nits on the ledger, callout list and wire docs. ([66e38a03](https://github.com/NeoSapien-xyz/neo_sdui/commit/66e38a03ce1da8279d23e13ad0babc1c723344e5))
 - **FIX**(neo_sdui): keep later tab headers at section size; wrap long code chips. ([02d864e0](https://github.com/NeoSapien-xyz/neo_sdui/commit/02d864e0052983aa7f75ab5498d06e35571dee04))
 - **FIX**(neo_sdui_syntax): render code on the themed code surface. ([b2490d7a](https://github.com/NeoSapien-xyz/neo_sdui/commit/b2490d7a3cc8df834052f45bec8571a520215fbb))
 - **FIX**(neo_sdui): load the real emphasis face; theme the code chip and faq caret. ([edc46f96](https://github.com/NeoSapien-xyz/neo_sdui/commit/edc46f96b88a976b0ce3999ce9b339b8379ea55b))
 - **FIX**(neo_sdui): skip the css angle transform on an empty box. ([de5ef22a](https://github.com/NeoSapien-xyz/neo_sdui/commit/de5ef22a5216a612e016e67f70e72afc7687d106))
 - **FIX**(figwire): reject compile values that would not build or point at the wrong key. ([664a2719](https://github.com/NeoSapien-xyz/neo_sdui/commit/664a2719ac46228c6fcede09d0ccb9935631c1d5))
 - **FEAT**(neo_sdui): let a caption run carry an inline link like the pwa's <a>. ([8170c2fa](https://github.com/NeoSapien-xyz/neo_sdui/commit/8170c2fa56a3c461e8c75cf529d3e1710b7822c9))
 - **FEAT**(neo_sdui): theme the callout list, accordion title and card border inset. ([ec9ed84c](https://github.com/NeoSapien-xyz/neo_sdui/commit/ec9ed84c179b8b9fb59c3454cd57160fea65d5fc))
 - **FEAT**(neo_sdui): tint callouts per tone and tighten picker and use-case rows. ([48d256f3](https://github.com/NeoSapien-xyz/neo_sdui/commit/48d256f3c7dd71d50c9e31b400cf9e016c0420f6))
 - **FEAT**(neo_sdui): let a step carry a link row with open and copy. ([72acfa84](https://github.com/NeoSapien-xyz/neo_sdui/commit/72acfa847085d06a7cf98929c7c0d3568e8883b1))
 - **FEAT**(neo_sdui): render headers inside a tab panel on a subheading role. ([d437dc57](https://github.com/NeoSapien-xyz/neo_sdui/commit/d437dc577479c4d1e3e9b246e1e49f8bc1a57cb4))
 - **FEAT**(neo_sdui): add an accordion block. ([ee3795ad](https://github.com/NeoSapien-xyz/neo_sdui/commit/ee3795ad847667910d2ef2abc674948a38bc1736))
 - **FEAT**(neo_sdui): let the faq take card items and a glyph caret from the theme. ([0ae38de2](https://github.com/NeoSapien-xyz/neo_sdui/commit/0ae38de2ce90f4c549d39f8400c424fbde7eac57))
 - **FEAT**(neo_sdui): let callouts take tint, border, radius and padding from the theme. ([d06323a6](https://github.com/NeoSapien-xyz/neo_sdui/commit/d06323a6b2e03e95c48ca9572c1644bce139cf73))
 - **FEAT**(neo_sdui): split section and inner spacing; theme header and text roles. ([080f5cb3](https://github.com/NeoSapien-xyz/neo_sdui/commit/080f5cb36999a3c4b2a23eefb56ee25d12eecc17))
 - **FEAT**(neo_sdui): let steps take their look and label format from the theme. ([622106ef](https://github.com/NeoSapien-xyz/neo_sdui/commit/622106ef52df158e08a93b6ae9c3a441bfa3ddf2))
 - **FEAT**(neo_sdui): let picker cards, list rows and plain groups take styles. ([d277a3ab](https://github.com/NeoSapien-xyz/neo_sdui/commit/d277a3ab271903a8c632551489cf8df011ac2401))
 - **FEAT**(neo_sdui): let the tab switcher take its look from the theme. ([c0c6c89a](https://github.com/NeoSapien-xyz/neo_sdui/commit/c0c6c89ac35eca21568108988b226f6eeee7140f))
 - **FEAT**(neo_sdui): add per-block component styles to the theme. ([913f0af9](https://github.com/NeoSapien-xyz/neo_sdui/commit/913f0af9e0b60b8f3ac2ed1e04278b880270770e))
 - **FEAT**(neo_sdui): let the theme supply icon glyphs as builders. ([3321b2aa](https://github.com/NeoSapien-xyz/neo_sdui/commit/3321b2aaef6da10466087539c112753b203e6be6))
 - **FEAT**(neo_sdui): render strong text runs at weight 500. ([3f755524](https://github.com/NeoSapien-xyz/neo_sdui/commit/3f75552470d85649066dcbd3d069e4d8cf523846))
 - **FEAT**(neo_sdui): add NeoCssAngle so a css gradient angle holds on any box. ([412e6c9b](https://github.com/NeoSapien-xyz/neo_sdui/commit/412e6c9b1f01a4c6fd6e696d9ec2e97a863ad140))
 - **FEAT**(figwire): track the mcp theme ledger and compile it straight into the app file. ([a3f7dc54](https://github.com/NeoSapien-xyz/neo_sdui/commit/a3f7dc5455bff6ada97077da9722ae88fde93f14))

#### `neo_sdui_syntax` - `v0.1.1`

 - **FIX**(neo_sdui_syntax): keep the language badge inside the code box. ([80c7f6a4](https://github.com/NeoSapien-xyz/neo_sdui/commit/80c7f6a4766ddd40d829b2bb1b81bafa8e1207ce))
 - **FIX**(neo_sdui_syntax): render code on the themed code surface. ([b2490d7a](https://github.com/NeoSapien-xyz/neo_sdui/commit/b2490d7a3cc8df834052f45bec8571a520215fbb))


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

