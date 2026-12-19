---
name: design-ascii
description: "Use when the owner asks for a quick ASCII or text wireframe of a Shopify admin screen or storefront widget: 2-3 genuinely different layout options drawn as monospace text, every region mapped to a real Polaris s-* component or app block. Vietnamese triggers - vẽ ascii, wireframe ascii, phác bằng chữ, vẽ nháp bằng text, wireframe nhanh trong chat. Not for grey canvas layouts (design-sketch) or built screens (design-build)."
argument-hint: "[app] [screen / widget]"
---

# ASCII wireframe

Sources: Brad Frost's `ds-ascii` @ 6bf0293 (grammar, archetypes, building with a helper) and humbleteam's `ascii-wireframes` @ d8db13a
(ask for the main job, draw several directions), plus a survey of 30 skills on 24/11/2026 (ideas, not text; list in `NOTICE.md`).
Restored 10/12/2026 from the deleted `wireframe-ascii` skill (git `5008bc0^`), without its scripts (owner's call); from here on this version is Kise's.

ASCII is a draft for settling structure, **only when the owner asks**. It replaces neither the build step nor a dev spec.
Called directly by the owner.

## Paths

Resolve on the current machine before running commands. Start from this bot's Git root (`<Kise repo>`).

| Symbol | Path |
|---|---|
| `$A` | `<Kise repo>/skills/design-ascii` (this folder) |
| `$KD` | `<Kise repo>/design/<app>/<screen>/`: `ascii.md`, `WIRE.md`. Not in git |

| File | Read when |
|---|---|
| `$A/references/grammar.md` | First time in a session: frame, labels, type ramp, button ranks, fields, fidelity |
| `$A/references/archetypes.md` | A region you do not know how to draw (hero, overlay, media…) |
| `$A/references/profile-polaris-admin.md` | Every screen: `s-*` tags, icon table, banned characters; the Storefront section for widgets |

## Flow

1. **Understand the screen.** Existing screen: read its code in the app repo or the owner's image before drawing. A brief already in
   the OpenDesign project (`BRIEF.md`) is the source; otherwise start `$KD/ascii.md` with a 3-line brief: user, main job, data.
2. **Main job.** One sentence: what the merchant opens this screen to do first. Inferred from the ticket, Momoi's spec or code: mark
   `[default]`. Cannot infer: ask the owner exactly one question with 2–3 choices. The main job decides what sits on top.
3. **Pick 2–3 genuinely different directions** (the owner may name another number, max 5). They differ in what comes first, how
   things group, or the interaction type (table, timeline by staff, cards), not just block order. Each direction is one hypothesis:
   "If the merchant mostly does X, put Y on top." Two directions with the same structure: drop one and say so. Order from safe to
   bold: A closest to the current screen, the last one changes the most; each gets one trade-off line (gains, losses).
4. **Draw with fixed widths.** Pick the frame width first (76–78, or 40 for 375), then pad every line to it; child frames
   fit inside the parent's inner width (parent minus 4). Columns in a table get fixed widths, cells padded with spaces.
5. **Write `$KD/ascii.md`.** One section per direction: hypothesis, trade-off, the frame in a ``` block, ANATOMY, a **Why** line
   (explain the decision, e.g. "Pattern X because…", not a catalog recap), DEVIATIONS if any. After the directions, a **state matrix**:

       | State | A | B | C |
       | Empty · No filter results · Loading · Load error · One item · Long text overflow · Dirty form (save bar) | required / optional (why) / n/a |

   A required state that changes the layout gets its own frame, state label inside the frame (`(Empty state)`); otherwise one line.
6. **Check every frame line has the same display width and none exceeds 78:**
   `python3 -I -c "import sys,unicodedata as u;[print(i,sum(2 if u.east_asian_width(c) in 'WF' else 0 if u.combining(c) else 1 for c in l.rstrip('\n')),l.rstrip()) for i,l in enumerate(open(sys.argv[1]),1) if l[:1] in '│║┃╔╚┏┗┌└╠┣├'] " $KD/ascii.md`
   Lines inside one frame must show one width. Also scan for emoji and banned characters (profile). Fix and rerun; still wrong after
   three passes: stop, show the owner the offending lines.
7. **Present.** Paste each direction's frame into chat in a ``` block; one strongest line and one weakest line per direction; my
   recommendation with the reason. Ask the owner to pick, one question.
8. **Owner picks.** Write `$KD/WIRE.md`: chosen direction (copy the frame), the approval sentence verbatim, what was dropped, open
   questions. Building continues with **design-build** and keeps exactly the decided structure.

## Differences from the original grammar (this section beats `grammar.md`)

- **78-column cap** for the whole frame, to fit Orca chat and an 80-column terminal. Wide screens 76–78; narrow (375) frame 40.
- **Borders by level:** double `╔═╗` is `s-page`; heavy `┏━┓` is `s-section`; light `┌─┐` for child blocks, popovers, modals. Region tag
  `[n] <tag>` sits on the border, only on containers.
- **Admin never draws Shopify's chrome** (sidebar, top bar): only the app part, starting from the title bar.
- **Buttons:** primary `▐ Label ▌` (one line, default) or three lines `▛▀▜ ▌ ▐ ▙▄▟` when there is room; secondary `[ Label ]`; tertiary
  plain text or `Label ›`; critical buttons noted `tone="critical"` in ANATOMY. One primary per screen.
- **Icons:** only the profile's icon table; ANATOMY records `s-icon type`. Emoji and banned characters break columns.
- **Fields:** `[ Placeholder ______ ]`; select `[ Value ▾ ]`; search `[ ⌕ Search … ]`; inline error is a `✕ <message>` line right
  below. Disabled adds `⊘` before the label.
- **Tables:** columns separated by spaces, horizontal rules between rows, no vertical rules (like Polaris). Two-line cell: name on top, secondary below.
- **Text:** UI labels in English, sentence case per Shopify; spaced page titles (`A P P O I N T M E N T S`) only draw the h1 level.
  Real sample data, no made-up numbers.
- Drop ds-ascii's "Related course lessons" section.

## ANATOMY

Under each frame, in its own ``` block:

    ANATOMY
    [1] s-page heading="Appointments"
        · primary-action → s-button variant="primary" "New appointment" (icon plus)
        · secondary-actions → s-button "Export" (icon export)
    [2] s-section padding="none" › s-table paginate
        · ⌕ → s-search-field · ◍ ▾ → s-select "Staff" · ◷ ▾ → s-select "Date range"
        · Status → s-badge: ✓ success · ◌ caution · ✕ critical
        · ⋯ → s-button variant="tertiary" icon="menu-horizontal" › s-popover › s-menu
    Unmapped: tabs (App Home has no tabs)

- Tags, props, icons from the profile are `[verified]`; anything inferred and not looked up is `[not checked]`.
- Not in the profile: `<unmapped: x>`, never invent a tag name.
- design-system patterns (time picker, staff calendar, empty screen…) cite the pattern file name.

## Do not

- No emoji, no characters outside the icon table inside frames.
- Do not write `ascii.md` or `WIRE.md` into an app repo; `$KD` is not in git, do not commit it.
- Do not send drawings to the BA or anyone else, no external chat, no GitHub comment.
- Do not treat the ASCII as code or a dev spec.

## Check before presenting

- [ ] Width check: one width per frame, cap 78, no emoji or banned characters, text in NFC.
- [ ] Each direction has its own hypothesis, ordered safe to bold, with trade-off and Why lines.
- [ ] State matrix complete; required layout-changing states have their own frame.
- [ ] ANATOMY covers every tagged region; icons carry `s-icon type`; unmapped is explicit.
- [ ] One primary per screen; real copy, per the glossary.
