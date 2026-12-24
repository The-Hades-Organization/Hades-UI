# Hades-UI

**English** · [Português (Brasil)](README.pt-BR.md)

gpui theme and components shared by the Hades apps.

## Crates

- `crates/hades-ui`: gpui lib with the Hades theme and the base components; `gallery` example.

## Status

Theme and components with the visual identity of the Hades web panel (inventory and divergences in
[`docs/identidade.md`](docs/identidade.md), gallery screenshots in `docs/identidade/`; the web panel screenshots stay out of the repo because they contain local data). Nothing specific to one tool goes in here.

## Usage

```rust
gpui_platform::application().run(|cx| {
    hades_ui::init(cx, hades_ui::ThemeMode::Light); // gpui-component + Hades palette
    // hades_ui::set_mode(cx, ThemeMode::Dark);     // switches the mode
});
```

`init` registers the embedded fonts, calls `gpui_component::init` and overrides its theme's colors, radius (0) and fonts with the tokens from
`DESIGN.md` (`~/.claude/skills/hades/DESIGN.md`). Button, input, select and the rest come from `gpui-component` with the
palette already applied. The lib's own components read `hades_ui::palette(cx)`; for a color outside what they cover, use
that palette and never a loose hex value.

Example: `cargo run --example gallery` (`-- --dark` opens in dark mode; the header button toggles it).

## Components

Only what is generic UI and appears in different design pages.

| Component | Role |
|---|---|
| `TopBar` | 48 px top bar, page background and primary baseline |
| `Rail`, `RailGroup`, `RailItem` | 248 px sidebar: river, light by distance, current item with metal gradient and obol, counter and `alive`; `on_select` (click and Enter/Space, visible focus) with the state in the caller |
| `PageHeader` | Marcellus 40 title and actions on the right |
| `Card` | borderless card, with corner brackets, Marcellus title, `description` and the `object` variant |
| `StatusBadge` | filled badge in the state color (`Tone`: neutral, live, ok, warn, bad, info, busy with a spinner) |
| `DataTable` | text table with selectable row, sorting and numeric column |
| `KpiStrip`, `Kpi` | strip of indicators |
| `Meter` | 4 px progress bar on a `--border` track |
| `TermBlock` | terminal block; `dim`, `warn` and `bad` per line |
| `EmptyState` | empty state; `fill` centers it in the free area |
| `IconButton` | 32 px icon-only ghost button, with a tooltip and a `pressed` state |
| `Page`, `MetaList` | content area that scrolls or fills the height (`fill_child`) and a label/value list that wraps lines |
| `RailStat` | status block in the `Rail` footer (label, value and `Meter`), like "Memória" (memory) in the panel |
| `StatusBar` | status bar at the bottom of the window |
| `Button` | square button: `ButtonKind` (secondary, primary, ghost, destructive, ghost-destructive, link), `ButtonSize` (md, xs, lg, icon), `loading` with a spinner, `disabled(reason)` with hatching and the reason in the tooltip |
| `SettingsGroup`, `SettingRow` | Configurações (settings) page: a group in a card and one row per key, with label, description, key in mono, a control for the type (`switch`, `number` with a range, `text`, `path`), origin badge (`SettingOrigin`: default, file, environment), inline error, disabled state and "Restaurar padrão" (restore default) (`on_reset`); environment origin makes the field read-only ("definido no ambiente" (set in the environment)); `validate_int` validates `int:min:max` |
| `SettingsBar` | action bar with "Salvar" (save) and "Descartar" (discard), active only with a pending change, and a "Salvo" (saved) notice; state in the caller |
| `Segmented` | choice of one option among a few; state in the caller (`selected`, `on_select`) |
| `FilterBar` | filter chips that turn on and off; state in the caller |
| `PathField` | read-only path with "Escolher" (choose) in the system file dialog (`on_pick`) |
| `MarkdownView` | read-only markdown document: headings `#` to `###`, lists and inline code; the rest appears as text |
| `Timeline` | timeline: time in mono and event; `sourced` adds a source badge (the color goes only on the badge) |
| `TextField` | text field (gpui-component's `InputState`) with a label and inline error; validation belongs to the caller |
| `CopyButton` | copies the text to the gpui clipboard and shows "Copiado" (copied) for 1.5 s; no IO on the UI thread |
| `Confirm` | confirmation dialog over the window, with the target in mono; render it last, only when open |
| `Switch` | 44×22 on/off switch with a 200 ms slide; state in the caller |
| `Menu`, `MenuEntry`, `ContextMenu` | menu with items, separator, dangerous item and disabled item; `ContextMenu` opens on right click |
| `Tip` | the panel's tooltip: `.tooltip(Tip::text("..."))` |
| `Toast` | notice with a 5 px bar in the `Tone` color, title, description and close; it emerges on entry |
| `Spinner`, `Skeleton`, `Dot` | spinner, placeholder with shimmer and state dot (with pulse) |
| `Kbd` | shortcut key |
| `Fio`, `FioState` | thread that is idle, measured, spinning (animated) or cut |
| `CommandPalette`, `PaletteItem` | command palette over the window: accent-insensitive search over label, description and group, a header per group, shortcut on the right, arrow keys, Enter and Esc; opening it with Ctrl K is up to the caller; `filter_palette` is the pure search |
| `Sparkline` | short trend (e.g. memory in the last hour) using only the caller's values |
| `AreaChart`, `ChartSeries` | area chart with a label per point, series that are dashed or without area, grid with round ticks (`nice_ticks`), reference line and hover tooltip |
| `LogView`, `LogBuffer` | log in mono with a tone per line, follow the end, search with highlighting (`match_ranges`) and an offset buffer (`LogBuffer::apply`) |

`DataTable` also accepts `Align::Numeric` (right, mono), `sorted` + `on_sort` (arrow and click on the header) and
`on_select` (click on the row). Sorting and selection belong to the caller.

Tokens in `hades_ui::tokens`: `Palette` (light and dark), `Tone`, the `size`, `space` and `control` scales, fonts,
fixed measurements and `motion` (the panel's durations and curves).

## Migrating from 0.1 to 0.2

- `Palette` gained fields (`line`, `popover`, `hover`, `accent`, `primary_hover`, `secondary_hover`, `danger_soft`,
  `danger_soft_hover`, `control_off`, `busy`, `metal`, `metal_ink`, `rail_accent`, `term_bad`, `term_warn`). Code that
  builds `Palette` as a literal must fill in the new ones; code that only reads `palette(cx)` changes nothing.
- `Tone` gained `Busy`. An exhaustive `match` on `Tone` needs the new arm.
- `Button`: `.primary()` stays; the new variants come in through `.kind(ButtonKind::...)` and `.size(ButtonSize::...)`.
- The design changed, not the API: `StatusBadge` is filled; `Card`, `TextField`, `PathField`, `EmptyState` and `KpiStrip`
  lost the border (corner brackets or a baseline instead); `Rail` is 248 px; `Meter` is 4 px; `PageHeader` uses
  Marcellus 40; `TopBar` is no longer dark. Review the screens that depended on these measurements.
- New components: `Switch`, `Menu`, `ContextMenu`, `Tip`, `Toast`, `Spinner`, `Skeleton`, `Dot`, `Kbd`, `Fio`.

## Fonts and license

Figtree (400, 600), Marcellus (400) and Geist Mono (400, 600) are embedded in the binary; `init` registers them and the
theme already uses Figtree and Geist Mono. No system font installation is needed. Origin, commit and how the instances
were generated: `crates/hades-ui/assets/fonts/README.md`. The three families are SIL OFL 1.1 (text in
`OFL-<Family>.txt` in the same folder), compatible with the crate's MIT license; when you redistribute the binary, keep
these notices.

## Icons

The `icons` module embeds 171 SVGs (`assets/icons/`), rendered by gpui's `svg()` in the text color. They come from Lucide
v0.460.0 (ISC license, text in `assets/icons/LICENSE`) and from the panel's own icons (origin `hades` in `icons/set.rs`),
generated for Hades, with no third-party license, under this repository's MIT license. `IconName::ALL` lists them
all; `Icon` draws one; `brand_mark` and `HADES_MARK` provide the brand glyph. `RailItem`, `Button`, `Toast` and `Menu`
accept an optional icon (`Menu::icon(index)`), and `Rail::brand(RailBrand)` puts the brand at the top of the sidebar. The brand shows the tool's name, not "Hades":
`RailBrand::new("Moirai").subtitle("planos e estimativas")` (plans and estimates); `RailBrand::hades()` is only for the
Hades panel. The changes are additive, with no API break.

## Migrating from 0.2.5 to 0.3.0

Additive, with no API break; the version jump marks the new embedding contract.

- `hades_ui::embed`: the `FerramentaEmbutida` contract (with `FerramentaInfo`, `TelaInfo`, `Comando` and `Embutida`) for
  the panel to embed a tool's view without the tool's rail. The tool declares its id, title, icon, screens and commands;
  the panel draws the rail and the palette and calls `render_tela` and `executar`. `ids_repetidos` checks the contract
  in a test of the tool. Only the trait and the types: no tool implements it yet.
- New components: `CommandPalette`, `Sparkline`, `AreaChart` and `LogView`, with the pure logic exposed for testing
  (`filter_palette`, `nice_ticks`, `chart_y_max`, `match_ranges`, `visible_lines`, `LogBuffer`).
- The gallery gained the "Paleta, gráficos e log" (palette, charts and log) card (a button or Ctrl K opens the palette),
  with fictional data.

## Migrating from 0.2.4 to 0.2.5

Additive, with no API break.

- New components for each tool's Configurações page: `SettingsGroup`, `SettingRow`, `SettingOrigin`, `SettingsBar` and
  `validate_int`. The lib does not read files or store values: the app passes the value, origin and error on each render
  and receives `on_change`, `on_pick`, `on_reset`, `on_save` and `on_discard`. Number and text use `InputState` (the same
  one as `TextField`).
- `Meter` above 100%: the bar fills in the danger color with a cut at the tip and, without `value`, the label shows the
  real percentage ("130%"). Before, the value was capped at 100%; callers that passed a fraction above 1 will see the
  change.
- `Card::note(text)`: a secondary note in the body (12 px, faint color), for counts such as "2 evento(s) e 1 métrica(s)"
  (2 events and 1 metric).
- The gallery gained the settings section at the end (`--fim`), with fictional data.

## Note on v0.2.4

`v0.2.4` replaces `v0.2.3` only in the data of the gallery and of the screenshots in `docs/identidade/`, which now use fictional examples. The API did not change.

## Migrating from 0.2.2 to 0.2.3

Additive, with one fix that affects all apps: `Page` scrolls again when the content exceeds the window.

- Theme in the window: `Rail::theme_toggle()` puts the light/dark button in the sidebar footer, with no top bar.
  `--dark` still works at startup.
- Collapsible sidebar: `Rail::collapsed(bool).on_collapse(..)`; when collapsed, it shows only the icons, with tooltips.
  The state (`recolhida: bool`) lives in the app.
- `Rail::footer(RailStat)` becomes `Rail::stat(RailStat)`, which uses the short form when collapsed.
- `RailItem::count(done, total)` shows a counter per item ("0/1").
- `Card::badge`/`status` (state badge in the header), an action in the header, and `MetaList` and `Meter` that can be
  combined inside the card (`MetaList::element`). With `Card::fill`, the form stretches and the empty state is centered.
- `PageHeader`: title and subtitle on the left; actions and `.meta(text)`/`.meta_icon(IconName)` on the right;
  `.description` at full width below.
- `StatusBar::new(..).version("<app> <version>")` puts the version label at the right end; do not put the version in the text.
- Icons: 24 Lucide SVGs were rendered without a rectangle (server, layout-dashboard, pause, copy, panel-left-*, lock...);
  regenerated.
- The palette (warning) and the disabled primary button already followed the panel; no change.

By app:

- Moirai: `RailItem::count` where the reference has a counter; review the description text of Estimar (estimate), which
  is now full width; screens with a short table can use `Card::fill` + `DataTable::fill`.
- Thanatos: the form of Novo (new) in `Card::new().fill()` with a `div().flex_1()` spacer before the buttons; the cards of
  Fontes (sources) with `Card::badge`/`status`, `MetaList` and `Meter`.
- Caronte: header with `.meta("<branch> @ <sha>").meta_icon(IconName::GitBranch)` and secondary actions
  (`ButtonKind::Ghost`); the Partes (parts) and Worktrees cards with a badge and an action in the header;
  `.version("caronte <version>")`.

## Migrating from 0.2.1 to 0.2.2

Additive, with three changes in appearance:

- `TopBar` no longer shows "gpui" on the right; use `.trailing(...)` to keep it. The apps do not need `TopBar`: the window
  is complete with `Rail` + `Page` + `StatusBar`, and state/theme fit in `RailStat` and `PageHeader::action`.
- `TermBlock` uses the panel's pinkish block by default, with `.copy(id, text)` built into the corner; `.terminal()` goes
  back to the dark background.
- `FilterBar` has new chips (secondary background, active ones with a check mark and a primary baseline).

New: `IconButton`, `Page`, `MetaList`, `RailStat`, `PageHeader::subtitle`/`description`, `Card::meta`/`action`/`fill`,
`Meter::label`/`value`, `DataTable::fill`/`empty`, `EmptyState::fill`, `RailItem::subtitle`, `Rail::footer`.

## Relationship with Hades-Skill

This is part of the Rust rewrite of the [Hades-Skill](https://github.com/The-Hades-Organization/Hades-Skill) tools. Hades-Skill remains the source until the cutover, when it starts calling the binary.

## License

MIT. See `LICENSE`.
