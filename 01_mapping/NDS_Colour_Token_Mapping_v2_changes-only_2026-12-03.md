# Colour token mapping v2: changes only

Changes and additions since the October Final table (11 Oct 2026), updated 3 Dec 2026. Values are FTN, from the NDS library of 31 Oct 2026. The full table is `NDS_Colour_Token_Mapping_v2_2026-12-03.csv`.

| Ref | Legacy token | Action | New mapping | FTN Dark / Light | Note |
|---|---|---|---|---|---|
| M-7 | `--content-on-active` | Change | color/content/primary-inverted | #000000 / #FFFFFF | Text on content-active. October target gave black on violet in FTN Light. |
| M-3 | `--overlay-gradient` | Change | legacy gradient: linear-gradient(0deg, black 40% to transparent), dark at the bottom | gradient / gradient | Keep the legacy gradient. The NDS one is reversed (dark at the top). |
| M-1 | `--overlay-scrim` | Change | color/overlay/scrim at 65% | #000000 @65% / #000000 @65% | Keep the 65% alpha. The October mapper made it solid black. |
| M-5 | `--border-brand` | Implement | color/border/brand | #FFDB01 / #5507DA | The October mapper approximated it with surface/brand. |
| M-4 | `--border-offer-badge` | Implement | color/border/offer-badge | #C8E651 / #798B31 | Not implemented by the October mapper. |
| M-2 | `--content-live` | Implement | color/content/mk-content-live | #17CF2F / #17CF2F | The October mapper used yellow. Use the October target (green). |
| M-4 | `--content-offer-card-badge` | Implement | color/content/offer-badge | #C8E651 / #566222 | Not implemented by the October mapper. |
| M-4 | `--content-offer-card-badge-active` | Implement | color/content/on-offer-badge | #000000 / #FFFFFF | Not implemented by the October mapper. FTN Light: white, pending a library change. |
| M-4 | `--surface-offer-card-badge` | Implement | color/surface/offer-badge | #C8E651 / #566222 | Not implemented by the October mapper. FTN Light filled badge: lime/30, pending a library change. |
| M-4 | `--surface-offer-card-time-badge` | Implement | color/surface/mk-offfer-card-time-badge | #FFFFFF @4% / #FFFFFF | Not implemented by the October mapper. |
| M-9 | `--border-alpha-white-10` | Map (was retire) | color/border/alpha-10 at 10% | #FFFFFF @10% / #000000 @10% | Still used (time badge, betslip history). Same values. |
| M-9 | `--border-alpha-white-20` | Map (was retire) | color/border/alpha-20 at 20% | #FFFFFF @20% / #000000 @20% | Same values. |
| M-9 | `--border-brand_hover` | Map (was retire) | color/surface-hover/brand | #FFDE14 / #F1CF00 | Still used (outcome button hover). |
|  | `--content-active-alpha-30` | Map (was retire) | color/content/active at 30% | #FFDB01 @30% / #5507DA @30% | Already mapped by the October mapper. |
| M-9 | `--content-form-label-text` | Map (was retire) | color/content/form-label-text | #FFFFFF / #FFFFFF | Still used (on-banner buttons, chat, offer app). Same values. |
|  | `--content-on-content-primary` | Map (was retire) | color/content/on-content-primary | #FFFFFF / #000000 | Already mapped by the October mapper. Same values. |
| M-9 | `--gm-background-base` | Map (was retire) | color/background/gm-base | #18181E / #B0B0C0 | Already mapped by the October mapper. |
| M-9 | `--gm-border-base` | Map (was retire) | color/border/gm-base | #141419 / #8888A0 | Still used (chat thread, betslip). |
|  | `--surface-brand-alpha-30` | Map (was retire) | color/surface/brand at 30% | #FFDB01 @30% / #FFDB01 @30% | Production name of the October typo row sruface-brand-alpha-30. |
|  | `--surface-input-active` | Map (was retire) | color/surface/input | #141419 / #EBEBEF | Already mapped by the October mapper. |
| M-9 | `--surface-input-inactive` | Map (was retire) | color/surface/input | #141419 / #EBEBEF | Still used (old switch). |
| M-9 | `--surface-input-text-inactive` | Map (was retire) | color/surface/input-text-inactive | #64647D / #B0B0C0 | Still used (old switch track, segment tabs). |
| M-9 | `--background-ako-bottom` | Add | color/surface/secondary | #18181E / #F3F3F5 | AKO cards. |
| M-9 | `--background-ako-hub-bottom` | Add | color/surface/secondary | #18181E / #F3F3F5 | AKO hub cards, ticket arena. |
| M-9 | `--community-hover` | Add | color/surface-hover/panel | #2F2F39 / #F5F5F5 | Community cards. |
| M-9 | `--primary-70` | Add | color/surface/primary at 70% | #22222A @70% / #FFFFFF @70% | Glassmorphic dialog footer (70%). |
| M-8 | `--color-border-mk-border-offer-badge` | Add | color/border/offer-badge | #C8E651 / #798B31 | feg-tokens repo name, not in Figma. Alias it. |
| M-8 | `--color-content-mk-content-offer-card-badge` | Add | color/content/offer-badge | #C8E651 / #566222 | feg-tokens repo name, not in Figma. Alias it. |
| M-8 | `--color-content-mk-content-offer-card-badge-active` | Add | color/content/on-offer-badge | #000000 / #FFFFFF | feg-tokens repo name, not in Figma. Alias it. |
| M-8 | `--color-surface-mk-surface-offer-card-badge` | Add | color/surface/offer-badge | #C8E651 / #566222 | feg-tokens repo name, not in Figma. Alias it. |
| | 15 legacy `--color-*` aliases | Add | `black` → content/perma-black, `btn-on-negative` → content/on-negative, `btn-on-positive` → content/on-positive, `btn-on-primary` → content/on-brand, `highlight` → surface/brand, `info` → meaning/info, `negative` → meaning/negative, `positive` → meaning/positive, `primary` → surface/brand, `primary--darker` → surface/brand-dark, `primary-contrast-text` → content/on-brand, `scoreboard-highlight` → surface/brand, `secondary` → surface/brand, `secondary--darker` → surface/brand-dark, `white` → content/perma-white | | Already in the October mapper; not in the October table. |

**45 rows:** Change 3, Implement 7, Map (was retire) 12, Add 23.

## Scoped overrides (new since 26 Nov)

The global mapping above stays. In these places the component uses another token.

| Ref | Legacy variable | Where | Use instead | Themes and brands |
|---|---|---|---|---|
| A-1 | `--background-base` | Ticket arena cards (.arena-record), used as a card fill | color/surface/secondary #18181E | Dark |
| B-3 | `--gm-border-base` | Betslip history detail, line under each leg in the left panel | color/border/primary #0E0E11 | Dark |
| C-1 | `--gm-border-base` | Community chat (.chat-forum-root): thread connector lines, curved corner, chat input top border | color/border/alpha-20 (white 20% Dark, black 20% Light) | Both themes, all brands |
| L-1 | `--color-secondary-text` | Login dialog, for example the locked-account icon (production value is EMPTY in CP and PSK Dark) | color/content/tertiary (Dark #B0B0C0, Light #64647D) | Both themes, all brands |
| L-2 | `--color-primary` | Login 2FA / phone verification SMS resend line | Line color/content/secondary, link color/content/active. Do not use --color-primary for text. | Both themes, all brands |
| M-7 | `--content-on-active` | Text on the bg-content-active / f-bg-content-active / u-bg-content-active utility classes | color/content/primary-inverted | Both themes, all brands |
| M-11 | `--border-tertiary` | Mooncake secondary button .fortuna-button--secondary | transparent at rest | Dark, all brands |
| M-12 | `--surface-action-regular` | Mooncake switch, off state: knob | color/content/disabled #64647D | Dark, all brands |
| M-12 | `--surface-input` | Mooncake switch, off state: track | color/surface/panel #292933 | Dark, all brands |
| M-13 | `--color-primary` | Text: .text-color-primary, .f-text-color-primary and hover/visited variants (my-account links and others) | color/content/active (FTN Dark #FFDB01, FTN Light #5507DA, CP Dark #FFEC00, CP Light #D2252A, PSK Dark #75A6FF, PSK Light #1752BF). Fills keep surface/brand. | Both themes, all brands |
| M-14 | `--content-disabled` | Disabled Mooncake button .fortuna-button--disabled (text and border) | color/content/tertiary #B0B0C0 | Dark, all brands |
| M-15 | `--positive` | Positive green used as text: .text-positive, .text-meaning-positive, .f-text-positive | color/content/money #35E94D (fills keep meaning/positive) | Dark, all brands |
| O-2 | `--border-tertiary` | Odds and CTA buttons at rest: odds-button2, ako-card-odd, player props outcome-button | transparent (hover, raised/lowered and selected keep their own borders) | Dark, all brands |
| O-4 | `--surface-secondary` | Bars inside match cards (.fixture-card) | color/background/base #0E0E11 | Dark |
| O-6 | `--border-brand_hover` | Player props outcome-button hover border | color/content/active (violet #5507DA) | FTN Light |
| O-6 | `--surface-selected-hover` | Odds button hover border | color/content/active (violet #5507DA) | FTN Light |
| O-7 | `--surface-action-regular` | Carousel and hero banner arrow buttons (design change, not caused by the migration) | Background color/content/primary, arrow color/content/primary-inverted | Both themes, all brands |
| Q-1 | `--background-progress-bar` | MatchMaster quiz card progress track | color/border/alpha-20 | Dark, all brands |
| Q-1 | `--content-disabled` | MatchMaster disabled quiz button (uses content-disabled as a background) | Background color/content/tertiary, text color/content/primary-inverted (Dark #B0B0C0 / black, Light #64647D / white) | Both themes, all brands |
| S-1 | `--surface-secondary` | Swipe & Bet betslip card and its legs | color/surface/panel #292933 | Dark |
| U-1 | `--border-secondary` | User profile app: profile frame and statistics cards | color/border/alpha-10 (about #292929 on #121212) | Dark |
| U-2 | `--surface-brand--hover` | User profile statistics charts, second series (hover token used as a chart colour) | color/surface/brand at 35% | Both themes, all brands |

**Also required (M-6):** the mapper must declare every legacy variable it does not map (67 per theme) with its production value, or those colours render transparent. The list is in the full table.
