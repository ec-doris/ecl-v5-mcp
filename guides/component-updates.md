# ECL EC component updates (v5.5.0)

This guide records the v5.5.0 component contract changes included in this MCP
package. The bundled ECL source is pinned to commit
`c4da3a6efcd202b28da6714d7fac95bd21f25a4a`. Use the matching HTML examples and
Twig templates from `components_list`, `component`, and `component_template`;
the asset setup is described in [`assets`](assets.md).

## Markup and parameter changes

| Component | v5.5.0 contract |
| --- | --- |
| Source | New `source` subcomponent for citation labels, links, and plain-text sources. `animated-numbers`, `fact-figures`, and `blockquote` now render sources through this template. Preserve the generic `ecl-source*` classes alongside parent-specific extension classes. |
| Blockquote | Add `sources` and `sources_label` to render references under the author in the attribution. Sources can be ECL link objects or plain strings. |
| Category filter | Expandable items use native `<details>` and `<summary>`. Pass `expand_all` and/or `collapse_all` button objects to show controls. The root `name` now works with those controls and is applied to first-level details. |
| Description list | A definition item can set `more_popover: true` to reveal its hidden entries in a popover. Set `popover_close_label` for the close button's accessible label. Keep the emitted `data-ecl-description-list-has-popover` and popover hooks. |
| Fact figures | The `highlighted` variant is available. Source markup now uses the shared Source subcomponent. |
| Gallery | The `portrait` variant is available. Supply `sr_video_length` and each video item's `video_length` so duration is announced to screen-reader users. |
| Highlighted search | Prefer `search_fields` over the deprecated `search_input` and `search_helper` parameters. Fields support text, select, and datepicker inputs, helper text, and relative widths. `background_color` accepts `light` or `dark`; `horizontal_alignment` supports left or center; `full_width` expands the layout. |
| Indicator | `variant` supports success, warning, and info; `position` supports left and standalone; `shape` supports oval. These parameters add `ecl-indicator--*` classes. |
| Quiz | Reveal cards can set `micro_title_question` and `micro_title_answer`; each is rendered with `ecl-quiz-card__micro-title`. |
| Tabs | Each item accepts `extra_attributes`, which are rendered on its tab item wrapper. The slider pager also handles the no-overflow case without an undefined pager element. |
| Tag | Link and removable tags accept an optional `icon` object. The icon is placed before the label; keep the `ecl-tag__icon--before` and `ecl-tag__label` wrappers. |

## Other v5.5.0 fixes

Several changes affect rendering or behavior without requiring new markup
parameters: empty multiple-select options are handled; tertiary EC buttons,
tags, mega-menu icons, and the EU footer envelope icon receive styling or icon
fixes; and description-list/default-HTML styling was corrected. Use the synced
v5.5.0 Twig files and CSS rather than carrying forward locally copied v5.4.0
templates or styles.

For the complete upstream change list, see the
[v5.5.0 release notes](https://github.com/ec-europa/europa-component-library/releases/tag/v5.5.0)
and the [ECL changelog](https://github.com/ec-europa/europa-component-library/blob/v5.5.0/CHANGELOG.md).
