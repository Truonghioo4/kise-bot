# Profile: Polaris web components in App Home (embedded admin)

Maps archetypes (`archetypes.md`) to real tags. Built by Kise 24/11/2026.

- `[verified]`: tag names, icon names, props present in `@shopify/polaris-types` **2.0.0**
  (`<design-repo>/node_modules/@shopify/polaris-types/dist/polaris.d.ts`, read 24/11/2026).
  Slots and rules checked against the Shopify App Home docs the same day.
- If the version changed, recheck before using this table:
  `jq -r .version <design-repo>/node_modules/@shopify/polaris-types/package.json`.
- Icon names in Shopify's gallery sometimes drift from the bundle (community.shopify.dev/t/40033): trust `polaris.d.ts`, not the gallery.

## Tags

| Archetype | Tag | Drawing notes |
|---|---|---|
| `page-shell` | `s-page` (`inlineSize` `small` · `base` · `large`) | Do not draw the admin sidebar or top bar: Shopify draws them. Only the app part |
| `site-header` (title bar) | `s-page heading` + slots `primary-action` (one primary button), `secondary-actions`, `breadcrumb-actions` (links only) | App Bridge lifts them into the title bar. The title bar has `accessory` for a status `s-badge` |
| app nav | `s-app-nav` (App Bridge) | Draw one line `Nav: A · B · C` above the frame if the screen needs it; one level, no Home item |
| `section`, `card` | `s-section` (`heading`, `padding="none"` for edge-to-edge tables or images) | Polaris has no separate card: a card is `s-section`. Header holds at most 2 actions, the rest go into a menu |
| `grid` | `s-grid` › `s-grid-item` | |
| layout | `s-stack`, `s-box`, `s-divider` | |
| text | `s-heading`, `s-text`, `s-paragraph`, `s-link`, `s-number` (tabular numbers) | |
| `button` | `s-button` (`variant` primary · secondary · tertiary, `tone="critical"`), `s-button-group`, `s-press-button`, `s-clickable` | One primary per screen |
| `field` | `s-text-field`, `s-search-field`, `s-select` › `s-option`, `s-number-field`, `s-email-field`, `s-money-field`, `s-url-field`, `s-password-field`, `s-text-area`, `s-date-field`, `s-date-picker`, `s-color-field`, `s-drop-zone` | |
| choice | `s-checkbox`, `s-switch`, `s-choice-list` › `s-choice`, `s-chip`, `s-clickable-chip` | |
| `form` | `form data-save-bar` + fields | The save bar belongs to App Bridge: draw `Unsaved changes  [ Discard ] ▐ Save ▌` at the top when the form is dirty |
| `table` | `s-table` › `s-table-header-row` › `s-table-header`; `s-table-body` › `s-table-row` › `s-table-cell` | Built-in pagination: `paginate`, `hasPreviousPage`, `hasNextPage`. Row actions in the last cell: tertiary, icon or menu. At most one severity signal per row |
| `list` | `s-unordered-list`, `s-ordered-list` › `s-list-item` | |
| `media` | `s-thumbnail`, `s-image`, `s-avatar` | |
| `overlay` | `s-modal` (`heading`, slots `primary-action`, `secondary-actions`), `s-popover`, `s-menu`, `s-tooltip`; large full-screen jobs `s-app-window` + `s-page` | Draw overlays apart from the page frame, linked by an "anchored to …" note |
| status | `s-badge` (`tone`), `s-banner`, `s-progress`, `s-spinner`, `s-empty-state`; toast is `shopify.toast.show` | Toasts are never for blocking errors |
| `footer` | `<unmapped: footer>` | Admin has no footer |
| tabs | `<unmapped: tabs>` | App Home **has no tabs**. Draw the tab shape, mark it unmapped, never invent a tag |
| time picker, staff calendar, date entry, empty screen, form errors, to-do, reordering | design-system patterns: `<design-repo>/patterns/INDEX.md` | Cite the pattern file name in ANATOMY |

## Icons

Only the characters below inside frames. The last column is the real `s-icon type`, recorded in ANATOMY. Characters marked `*` have
"ambiguous" Unicode width, like the box-drawing characters: 1 column in Vietnamese and English terminals.

| Char | Meaning | `s-icon type` | | Char | Meaning | `s-icon type` |
|---|---|---|---|---|---|---|
| `⌕` | search | `search` | | `◷` | time | `clock` |
| `▾` | open choice | `chevron-down` | | `▦`* | date | `calendar` |
| `⋯` | row menu | `menu-horizontal` | | `◍` | person, staff | `person` |
| `⋮` | vertical menu | `menu-vertical` | | `@` | email | `email` |
| `☰` | menu | `menu` | | `⌖` | location | `location` |
| `+` | add | `plus` | | `⌂` | home | `home` |
| `✕` | close, cancel | `x` | | `⤒` | export | `export` |
| `✓` | done, correct | `check` | | `⤓` | import | `import` |
| `✎` | edit | `edit` | | `↻` | refresh | `refresh` |
| `⌫` | delete | `delete` | | `⧉` | duplicate | `duplicate` |
| `‹` `›` | previous, next | `chevron-left`, `chevron-right` | | `⇗` | open external | `external` |
| `⇅` | sort | `sort` | | `⧩` | filter | `filter` |
| `⚑` | flag | `flag` | | `★`* | featured | `star` |
| `ⓘ`* | info | `info` | | `△`* | warning | `alert-triangle` |
| `⛭`* | settings | `settings` | | `▣`* | image | `image` |
| `⠿` | drag | `drag-handle` | | `⊘` | off, blocked | `disabled` |

Badge statuses: `✓ Confirmed` (tone success), `◌ Pending` (tone caution or info), `✕ Cancelled` (tone critical or neutral).

| Draw | Meaning | Tag |
|---|---|---|
| `[ ]` `[✓]` `[~]` | checkbox: unchecked, checked, indeterminate | `s-checkbox` (`indeterminate`) |
| `( )` `(•)` | radio | `s-choice-list` › `s-choice` |
| `(● )` `( ●)` | switch off, on | `s-switch` |
| `‹ Previous   Next ›` | table pagination: previous and next only, no page numbers | `s-table paginate` |
| `░░░░░░` | loading skeleton, same shape as what will appear | `s-spinner` or `shopify.loading` (say which in ANATOMY) |
| `▒▒▒▒▒▒` | image area | `s-thumbnail`, `s-image` |
| `▁▂▃▄▅▆▇█` | bar chart, sparkline | `<unmapped: chart>`: Polaris has no chart |
| `[!] <text>` | banner or inline warning | `s-banner tone="warning"` (`tone="critical"` for errors) |

**Banned inside frames:** every emoji (`🔍 📅 👤`), and characters with the emoji property even if they look like symbols:
`✉ ⚠ ⚙ ☎ ✔ ☑ ✏ ↗ ▶ ◀ ⤴ ☺`. There is no safe character for phone, lock, notification: write words (`Tel`, `Locked`).

## Storefront (theme app extension widget)

Storefront does not use Polaris: the widget inherits the theme's type and color. Region tags name the real block:
`[1] app block · <block name>` or `[1] app embed · <name>`; ANATOMY lists the block's settings (`schema`) instead of `s-*` tags. Do not
draw the theme's header or footer.
