## 0.2.0

Default look changes (apply to every theme, including ones that set none of the new styles):

 - Callout titles use `panelTitle` (falls back to emphasized `body`, as before) and a `warning` callout's title now takes `theme.warning` instead of `onSurface`.
 - Card titles use `rowTitle`; the card border sits on a 1px inset.
 - A header inside a tab panel renders at the `subheading` level (falls back to `title`) instead of section size.
 - Callout lists, accordion titles and FAQ carets read their look from the theme, with the old values as defaults.

 - **FEAT**(neo_sdui): let a caption run carry an inline link like the pwa's <a>.
 - **FEAT**(neo_sdui): theme the callout list, accordion title and card border inset.
 - **FEAT**(neo_sdui): tint callouts per tone and tighten picker and use-case rows.
 - **FEAT**(neo_sdui): let a step carry a link row with open and copy.
 - **FEAT**(neo_sdui): render headers inside a tab panel on a subheading role.
 - **FEAT**(neo_sdui): add an accordion block.
 - **FEAT**(neo_sdui): let the faq take card items and a glyph caret from the theme.
 - **FEAT**(neo_sdui): let callouts take tint, border, radius and padding from the theme.
 - **FEAT**(neo_sdui): split section and inner spacing; theme header and text roles.
 - **FEAT**(neo_sdui): let steps take their look and label format from the theme.
 - **FEAT**(neo_sdui): let picker cards, list rows and plain groups take styles.
 - **FEAT**(neo_sdui): let the tab switcher take its look from the theme.
 - **FEAT**(neo_sdui): add per-block component styles to the theme.
 - **FEAT**(neo_sdui): let the theme supply icon glyphs as builders.
 - **FEAT**(neo_sdui): render strong text runs at weight 500.
 - **FEAT**(neo_sdui): add NeoCssAngle so a css gradient angle holds on any box.
 - **FEAT**(figwire): track the mcp theme ledger and compile it straight into the app file.
 - **FIX**(neo_sdui): address pr review nits on the ledger, callout list and wire docs.
 - **FIX**(neo_sdui): keep later tab headers at section size; wrap long code chips.
 - **FIX**(neo_sdui_syntax): render code on the themed code surface.
 - **FIX**(neo_sdui): load the real emphasis face; theme the code chip and faq caret.
 - **FIX**(neo_sdui): skip the css angle transform on an empty box.
 - **FIX**(figwire): reject compile values that would not build or point at the wrong key.
 - **REFACTOR**(neo_sdui): give leadingIcon a colour override.

## 0.1.0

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

## 0.0.1

* TODO: Describe initial release.
