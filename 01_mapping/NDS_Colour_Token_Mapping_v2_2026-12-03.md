# Colour token mapping v2: October Final to now

**Date:** 3 Dec 2026 (update of the 26 Nov v2)
**Base:** `NDS_Sportsbook_to_Canonical_Colour_Token_Mapping_Final` (11 Oct 2026), and the CDN `uds-mapper` `1dc73a7a75e7.css` that implemented it
**Target values:** NDS / Tokens / Variables library, version 2416477373548507558 (31 Oct 2026). All colour values are FTN.
**Full table:** `NDS_Colour_Token_Mapping_v2_2026-12-03.csv`, one row per legacy variable (188 rows), with Dark and Light values for legacy, October and v2

## 1. Summary

| v2 action | Tokens | Meaning |
|---|---|---|
| Changed | 3 | The October target is replaced. |
| Changed (retire to mapped) | 12 | October said retire, but components still use the token, so it is mapped. |
| Implementation fix | 7 | The October target is right, but the October mapper did not implement it or approximated it. |
| Added | 23 | Not in the October table. Now mapped. |
| Kept (pass-through) | 67 | Not mapped yet. The production value must be kept, or the variable becomes undefined. |
| Unchanged (scoped override) | 11 | Same global target, but specific components must use another token (new since 26 Nov, see section 7a). |
| Unchanged (usage note) | 8 | Same target, with a usage rule found in testing. |
| Unchanged | 51 | Same as October. |
| Not in production CSS | 6 | October rows that do not exist on the production FTN site (typos, PSK-only names, unused gradients). |

**New since the 26 Nov v2:** 22 scoped overrides on 16 variables (section 7a) and the full list of component fixes (section 9), from testing across Fortuna, Casa and PSK in Dark and Light. No global mapping target changed.

**Read this first:**
- **The most important change is pass-through (M-6).** The mapper replaces the production Mooncake file, which has 193 variables, but declares only 116. Every variable it does not map must keep its production value; otherwise it renders transparent. This caused UDS reports #1 and #2.
- **Some values differ from the October table because of Foundation V2**, made after 11 Oct. In FTN Light, `content/active`, `content/selected`, `border/selected` and `border/brand` are now violet #5507DA, and `content/on-money` is white.
- **The www production token file (`ftn.css`) is an older build** (T-1). The v2 values here are the library values; they only appear on www after that file is rebuilt.

## 2. Changed

| Ref | Legacy token | October target | October mapper (as built) | v2 target | FTN values: legacy / October / **v2** | Reason | Evidence |
|---|---|---|---|---|---|---|---|
| M-7 | `--content-on-active` | color/content/on-active | `rgb(var(--color-content-on-active))` | color/content/primary-inverted | D #000000 / #000000 / **#000000**<br>L #FFFFFF / #000000 / **#FFFFFF** | Legacy on-active is text ON content-active (FTN Light: white on the old blue). NDS content/on-active is text on yellow surface/active, so the October target put black on violet #5507DA (APCA Lc 16.7). content/primary-inverted equals the legacy FTN values in both themes. Corrects the R2-F01 note. | Reproduced (betslip tab count badge) |
| M-3 | `--overlay-gradient` | KEEP AS STYLE | `var(--color-overlay-gradient)` | Legacy gradient kept: linear-gradient(0deg, black 40% to transparent), dark at the bottom | D gradient / gradient / **gradient**<br>L gradient / gradient / **gradient** | The NDS overlay gradient runs 180deg (dark at the top), so text on banner images loses its dark backing. Keep the legacy 0deg gradient (October table: KEEP_AS_STYLE). | Reproduced |
| M-1 | `--overlay-scrim` | color/overlay/scrim | `rgb(var(--color-overlay-scrim))` | color/overlay/scrim at 65% | D #000000 @65% / #000000 / **#000000 @65%**<br>L #000000 @65% / #000000 / **#000000 @65%** | The October mapper wrote rgb(var(--color-overlay-scrim)); the NDS token is the triplet 0 0 0, so the 65% alpha was lost and backdrops turned solid black. Keep the alpha. | Reproduced |

## 3. Changed: retire to mapped

October marked these for retirement, but components still use them (or the October mapper already mapped them with identical values). Retiring them would leave the variables undefined.

| Ref | Legacy token | October target | October mapper (as built) | v2 target | FTN values: legacy / October / **v2** | Reason | Evidence |
|---|---|---|---|---|---|---|---|
| M-9 | `--gm-background-base` | None (retire) | `rgb(var(--color-background-gm-base))` | color/background/gm-base | D #58585F / #18181E / **#18181E**<br>L #E2E2E4 / #B0B0C0 / **#B0B0C0** | October: retire. Mapped to color/background/gm-base by the October mapper; keep that. | Confirmed (production CSS) |
| M-9 | `--border-alpha-white-10` | None (retire) | `rgb(var(--color-content-primary) / 0.1)` | color/border/alpha-10 at 10% | D #FFFFFF @10% / #FFFFFF @10% / **#FFFFFF @10%**<br>L #000000 @10% / #000000 @10% / **#000000 @10%** | October: retire. Still used by the fixture-card time badge and betslip history. NDS alpha-10 is white 10% Dark and black 10% Light, identical to legacy. | Confirmed (production CSS) |
| M-9 | `--border-alpha-white-20` | None (retire) | `rgb(var(--color-content-primary) / 0.2)` | color/border/alpha-20 at 20% | D #FFFFFF @20% / #FFFFFF @20% / **#FFFFFF @20%**<br>L #000000 @20% / #000000 @20% / **#000000 @20%** | October: retire. color/border/alpha-20 is identical to legacy in both themes. | Confirmed (production CSS) |
| M-9 | `--border-brand_hover` | None (retire) | `(not mapped)` | color/surface-hover/brand | D #FFF6CE / (undefined) / **#FFDE14**<br>L #E8B20B / (undefined) / **#F1CF00** | October: retire. Still used by the outcome button hover border. Mapped to color/surface-hover/brand. | Confirmed (production CSS) |
| M-9 | `--gm-border-base` | None (retire) | `rgb(var(--color-border-gm-base))` | color/border/gm-base | D #3B3B44 / #141419 / **#141419**<br>L #D0D0D2 / #8888A0 / **#8888A0** | October: retire. Still used by chat thread lines, chat input and betslip. Mapped to color/border/gm-base by the October mapper; keep that. | Confirmed (production CSS) |
|  | `--content-active-alpha-30` | None (retire) | `rgb(var(--color-content-active) / 0.3)` | color/content/active at 30% | D #FFDB01 @30% / #FFDB01 @30% / **#FFDB01 @30%**<br>L #0125FF @30% / #5507DA @30% / **#5507DA @30%** | October: retire. The October mapper maps it to content/active at 30%; kept. No component use found. | Confirmed (production CSS) |
| M-9 | `--content-form-label-text` | None (retire) | `rgb(var(--color-content-form-label-text))` | color/content/form-label-text | D #FFFFFF / #FFFFFF / **#FFFFFF**<br>L #FFFFFF / #FFFFFF / **#FFFFFF** | October: retire. Still used by 8 component rules (on-banner outlined buttons, chat, offer app). color/content/form-label-text exists and is identical (#FFFFFF). | Confirmed (production CSS) |
|  | `--content-on-content-primary` | None (retire) | `rgb(var(--color-content-on-content-primary))` | color/content/on-content-primary | D #FFFFFF / #FFFFFF / **#FFFFFF**<br>L #000000 / #000000 / **#000000** | October: retire. The October mapper maps it to color/content/on-content-primary (same values); kept. No component use found. | Confirmed (production CSS) |
|  | `--surface-brand-alpha-30` | None (retire) | `rgb(var(--color-surface-brand) / 0.3)` | color/surface/brand at 30% | D #FFDB01 @30% / #FFDB01 @30% / **#FFDB01 @30%**<br>L #FFDB01 @30% / #FFDB01 @30% / **#FFDB01 @30%** | The October table lists it under the typo sruface-brand-alpha-30 (retire). The October mapper maps it to surface/brand at 30%; kept. | Confirmed (production CSS) |
|  | `--surface-input-active` | None (retire) | `rgb(var(--color-surface-input))` | color/surface/input | D #2E2E38 / #141419 / **#141419**<br>L #EFEFF0 / #EBEBEF / **#EBEBEF** | October: retire. The October mapper approximates it with surface/input; kept. No component use found. | Confirmed (production CSS) |
| M-9 | `--surface-input-inactive` | None (retire) | `rgb(var(--color-surface-input))` | color/surface/input | D #4B4B53 / #141419 / **#141419**<br>L #EFEFF0 / #EBEBEF / **#EBEBEF** | October: retire. The October mapper approximates it with surface/input; kept. Open: on the old switch track this is darker than the surface in Dark (design check). | Confirmed (production CSS) |
| M-9 | `--surface-input-text-inactive` | None (retire) | `rgb(var(--color-surface-input-text-inactive))` | color/surface/input-text-inactive | D #2E2E38 / #64647D / **#64647D**<br>L #E2E2E4 / #B0B0C0 / **#B0B0C0** | October: retire. Used by the old switch track and segment tabs. Mapped to color/surface/input-text-inactive. | Confirmed (production CSS) |

## 4. Implementation fixes

The October table is right; the October mapper did not follow it.

| Ref | Legacy token | October target | October mapper (as built) | v2 target | FTN values: legacy / October / **v2** | Reason | Evidence |
|---|---|---|---|---|---|---|---|
| M-5 | `--border-brand` | color/border/brand | `rgb(var(--color-surface-brand))` | color/border/brand | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #FFDB01 / **#5507DA** | The October mapper approximated it with surface/brand. Implement the October table target color/border/brand (violet in FTN Light). | Reproduced |
| M-2 | `--content-live` | color/content/mk-content-live | `rgb(var(--color-meaning-live))` | color/content/mk-content-live | D #17CF2F / #FFDB01 / **#17CF2F**<br>L #17CF2F / #FFDB01 / **#17CF2F** | The October mapper used meaning/live (yellow), which is invisible on white. The October table target (content/mk-content-live, green) is correct; implement it. | Reproduced (CEA CMS comment) |
| M-4 | `--border-offer-badge` | color/border/offer-badge | `(not mapped)` | color/border/offer-badge | D #C8E651 / (undefined) / **#C8E651**<br>L #C8E651 / (undefined) / **#798B31** | In the October table but not implemented by the October mapper, so badges stayed lime. Implement it. Fallback per theme to the FTN Figma value (olive in Light). | Confirmed (production CSS) |
| M-4 | `--content-offer-card-badge` | color/content/offer-badge | `(not mapped)` | color/content/offer-badge | D #C8E651 / (undefined) / **#C8E651**<br>L #C8E651 / (undefined) / **#566222** | In the October table but not implemented by the October mapper, so badges stayed lime. Implement it. Fallback per theme to the FTN Figma value (olive in Light). | Confirmed (production CSS) |
| M-4 | `--content-offer-card-badge-active` | color/content/on-offer-badge | `(not mapped)` | color/content/on-offer-badge | D #000000 / (undefined) / **#000000**<br>L #000000 / (undefined) / **#FFFFFF** | In the October table but not implemented by the October mapper, so badges stayed lime. Implement it. Fallback per theme to the FTN Figma value (olive in Light). FTN Light previewed as white on lime/30 (library change pending, design system). | Confirmed (production CSS) |
| M-4 | `--surface-offer-card-badge` | color/surface/offer-badge | `(not mapped)` | color/surface/offer-badge | D #C8E651 / (undefined) / **#C8E651**<br>L #C8E651 / (undefined) / **#566222** | In the October table but not implemented by the October mapper, so badges stayed lime. Implement it. Fallback per theme to the FTN Figma value (olive in Light). FTN Light filled badge previewed as lime/30 #566222 with white text (library change pending, design system). | Confirmed (production CSS) |
| M-4 | `--surface-offer-card-time-badge` | color/surface/mk-offfer-card-time-badge | `(not mapped)` | color/surface/mk-offfer-card-time-badge | D #FFFFFF @4% / (undefined) / **#FFFFFF @4%**<br>L #FFFFFF / (undefined) / **#FFFFFF** | In the October table but not implemented by the October mapper, so badges stayed lime. Implement it. Fallback per theme to the FTN Figma value (olive in Light). | Confirmed (production CSS) |

## 5. Added

| Ref | Legacy token | Family | v2 target | FTN values: legacy / October / **v2** | Reason |
|---|---|---|---|---|---|
| M-9 | `--background-ako-bottom` | Background | color/surface/secondary | D #18181E / (undefined) / **#18181E**<br>L #E2E2E4 / (undefined) / **#F3F3F5** | Not in the October table. Used by AKO cards. Mapped to color/surface/secondary (Dark identical; Light #E2E2E4 to #F3F3F5). |
| M-9 | `--background-ako-hub-bottom` | Background | color/surface/secondary | D #18181E / (undefined) / **#18181E**<br>L #FFFFFF / (undefined) / **#F3F3F5** | Not in the October table. Used by AKO hub cards and the ticket arena. Mapped to color/surface/secondary. |
|  | `--color-black` | Legacy --color-* alias | color/content/perma-black | D #000000 / #000000 / **#000000**<br>L #000000 / #000000 / **#000000** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
| M-8 | `--color-border-mk-border-offer-badge` | Legacy --color-* alias | color/border/offer-badge | D (undefined) / (undefined) / **#C8E651**<br>L (undefined) / (undefined) / **#798B31** | feg-tokens repo name, not a Figma variable and missing from the www build. Alias to color/border/offer-badge. |
|  | `--color-btn-on-negative` | Legacy --color-* alias | color/content/on-negative | D #FFFFFF / #FFFFFF / **#FFFFFF**<br>L #FFFFFF / #FFFFFF / **#FFFFFF** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-btn-on-positive` | Legacy --color-* alias | color/content/on-positive | D #FFFFFF / #FFFFFF / **#FFFFFF**<br>L #FFFFFF / #FFFFFF / **#FFFFFF** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-btn-on-primary` | Legacy --color-* alias | color/content/on-brand | D #000000 / #000000 / **#000000**<br>L #000000 / #000000 / **#000000** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
| M-8 | `--color-content-mk-content-offer-card-badge` | Legacy --color-* alias | color/content/offer-badge | D (undefined) / (undefined) / **#C8E651**<br>L (undefined) / (undefined) / **#566222** | feg-tokens repo name, not a Figma variable and missing from the www build. Alias to color/content/offer-badge. The repo points it at live green, a known regression. |
| M-8 | `--color-content-mk-content-offer-card-badge-active` | Legacy --color-* alias | color/content/on-offer-badge | D (undefined) / (undefined) / **#000000**<br>L (undefined) / (undefined) / **#FFFFFF** | feg-tokens repo name, not a Figma variable and missing from the www build. Alias to color/content/on-offer-badge. |
|  | `--color-highlight` | Legacy --color-* alias | color/surface/brand | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #FFDB01 / **#FFDB01** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-info` | Legacy --color-* alias | color/meaning/info | D #1F98F1 / #1661C4 / **#1661C4**<br>L #1F98F1 / #1661C4 / **#1661C4** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-negative` | Legacy --color-* alias | color/meaning/negative | D #D30006 / #C42D16 / **#C42D16**<br>L #D30006 / #C42D16 / **#C42D16** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-positive` | Legacy --color-* alias | color/meaning/positive | D #1EA200 / #0E7C1D / **#0E7C1D**<br>L #1EA200 / #0E7C1D / **#0E7C1D** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-primary` | Legacy --color-* alias | color/surface/brand | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #FFDB01 / **#FFDB01** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-primary--darker` | Legacy --color-* alias | color/surface/brand-dark | D #E8B20B / #E8B20B / **#E8B20B**<br>L #E8B20B / #E8B20B / **#E8B20B** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-primary-contrast-text` | Legacy --color-* alias | color/content/on-brand | D #000000 / #000000 / **#000000**<br>L #000000 / #000000 / **#000000** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-scoreboard-highlight` | Legacy --color-* alias | color/surface/brand | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #FFDB01 / **#FFDB01** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-secondary` | Legacy --color-* alias | color/surface/brand | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #FFDB01 / **#FFDB01** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
|  | `--color-secondary--darker` | Legacy --color-* alias | color/surface/brand-dark | D #E8B20B / #E8B20B / **#E8B20B**<br>L #E8B20B / #E8B20B / **#E8B20B** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
| M-8 | `--color-surface-mk-surface-offer-card-badge` | Legacy --color-* alias | color/surface/offer-badge | D (undefined) / (undefined) / **#C8E651**<br>L (undefined) / (undefined) / **#566222** | feg-tokens repo name, not a Figma variable and missing from the www build. Alias to color/surface/offer-badge. |
|  | `--color-white` | Legacy --color-* alias | color/content/perma-white | D #FFFFFF / #FFFFFF / **#FFFFFF**<br>L #FFFFFF / #FFFFFF / **#FFFFFF** | Legacy --color-* alias, not in the October table. Mapped by the October mapper; kept. |
| M-9 | `--community-hover` | Other | color/surface-hover/panel | D #4B4B53 / (undefined) / **#2F2F39**<br>L #E2E2E4 / (undefined) / **#F5F5F5** | Not in the October table. Mapped to color/surface-hover/panel. |
| M-9 | `--primary-70` | Other | color/surface/primary at 70% | D #3B3B44 @70% / (undefined) / **#22222A @70%**<br>L #FFFFFF @70% / (undefined) / **#FFFFFF @70%** | Not in the October table. Glassmorphic dialog footer: legacy surface-primary at 70%. Mapped to surface/primary at 70%. |

## 6. Kept via pass-through (M-6)

These variables are not mapped yet. The mapper must declare each of them with its production value, per brand and theme, until a mapping is decided. Each needs its own mapping decision later. Several have no NDS equivalent yet: statistics colours, marketing gradients, AKO gradients, the comment highlight and the hero container.

| Family | Variables |
|---|---|
| Background (2) | `--background-ako`, `--background-ako-hub` |
| Legacy --color-* alias (52) | `--color-alternative-highlight-background`, `--color-background`, `--color-background--darker`, `--color-background--darkest`, `--color-background--lighter`, `--color-background--lightest`, `--color-background-betslip-item`, `--color-background-lightest-2`, `--color-background-lightest-2-5`, `--color-background-lightest-3`, `--color-background-ticket--lighter`, `--color-badge`, `--color-btn-on-regular`, `--color-dark-shadow`, `--color-dark-shadow--darker`, `--color-dark-shadow--lighter`, `--color-favorit-plus-1`, `--color-favorit-plus-2`, `--color-favorit-plus-3`, `--color-favorit-plus-4`, `--color-gradient-primary--active`, `--color-gradient-primary--inactive`, `--color-gradient-secondary--active`, `--color-gradient-secondary--inactive`, `--color-icon`, `--color-icon-2`, `--color-info--darker`, `--color-info--lighter`, `--color-light-shadow`, `--color-light-shadow--lighter`, `--color-negative--darker`, `--color-negative--lighter`, `--color-positive--darker`, `--color-positive--lighter`, `--color-primary--lighter`, `--color-primary--placeholder`, `--color-primary-text`, `--color-secondary--lighter`, `--color-secondary-text`, `--color-secondary-text--betslip-item`, `--color-secondary-text--darker`, `--color-secondary-text--darker-1`, `--color-secondary-text--darkest`, `--color-secondary-text--lighter`, `--color-secondary-text--lightest`, `--color-secondary-text-dark`, `--color-statistics--neutral`, `--color-statistics-first`, `--color-statistics-first-alternate`, `--color-statistics-second`, `--color-statistics-second-alternate`, `--color-warning` |
| Other (gradient / marketing) (7) | `--gradient`, `--mk-ai-border-end`, `--mk-ai-border-mid`, `--mk-ai-border-start`, `--mk-ako-card`, `--mk-cas-cs-card`, `--mk-wc-ako-card` |
| Overlay (2) | `--overlay-gradient-primary-0deg-0-30`, `--overlay-gradient-primary-on-avatar-edit` |
| Surface (4) | `--surface-alpha-50-shift`, `--surface-alpha-50-shift_hover`, `--surface-comment-blocked`, `--surface-homepage-hero-container` |

## 7a. Scoped overrides (new since 26 Nov)

The global target stays as in the table. In the places listed, the component must use the token given instead. Applies to every variable row with an override, whatever its v2 action.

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

## 7. Unchanged, with usage notes

| Legacy token | Target | FTN values: legacy / October / **v2** | Usage note |
|---|---|---|---|
| `--border-selected` | color/border/selected | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #0125FF / #5507DA / **#5507DA** | FTN Light changed from blue #0125FF to violet #5507DA in Foundation V2 (after the October table). |
| `--content-active` | color/content/active | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #0125FF / #5507DA / **#5507DA** | Usage: when used as a background (badges, chips), text on it must be content/primary-inverted (M-7). |
| `--content-on-money` | color/content/on-money | D #000000 / #FFFFFF / **#FFFFFF**<br>L #000000 / #FFFFFF / **#FFFFFF** | Foundation V2: white in both themes (October table said no change). |
| `--content-selected` | color/content/selected | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #5507DA / **#5507DA** | FTN Light changed from yellow to violet #5507DA in Foundation V2 (after the October table). |
| `--odd-button-default` | color/odd-button/default | D #FFFFFF @10% / #FFFFFF @10% / **#FFFFFF @10%**<br>L #000000 @6% / #000000 @6% / **#000000 @6%** | Usage: odds-button2 hard-codes its own gradient and must use this token (O-1). |
| `--odd-button-hover` | color/odd-button/hover | D #FFFFFF @15% / #FFFFFF @15% / **#FFFFFF @15%**<br>L #000000 @10% / #000000 @10% / **#000000 @10%** | Usage: odds-button2 hover (O-1). |
| `--surface-brand` | color/surface/brand | D #FFDB01 / #FFDB01 / **#FFDB01**<br>L #FFDB01 / #FFDB01 / **#FFDB01** | Usage: a fill token. Not for icon or text colour; for brand-coloured icons use content/active (B-1). |
| `--surface-primary` | color/surface/primary | D #3B3B44 / #22222A / **#22222A**<br>L #FFFFFF / #FFFFFF / **#FFFFFF** | Usage: the match card should use the surface gradient (surface/secondary at the bottom, surface/primary at the top) instead of its hard-coded gradient (O-3). |

## 8. Not in production CSS

| October row | October target | Note |
|---|---|---|
| `--contet-placeholder` | color/content/placeholder | Typo row in the October table. The production name is --content-placeholder, which has its own row. Remove this row. |
| `--mk-card-gradient-1` | KEEP AS STYLE | Not defined in production FTN CSS. October decision (KEEP_AS_STYLE) stands. |
| `--mk-icon-nav-gradient` | KEEP AS STYLE | Not defined in production FTN CSS. October decision (KEEP_AS_STYLE) stands. |
| `--sruface-brand-alpha-30` | None (retire) | Typo row in the October table. The production name is --surface-brand-alpha-30, which has its own row. Remove this row. |
| `--surface-special-cta` | None (retire) | Not defined in production FTN CSS (PSK only, per the October note). October decision stands. |
| `--surface-special-cta-hover` | None (retire) | Not defined in production FTN CSS (PSK only, per the October note). October decision stands. |

## 9. Component fixes (not token mappings)

These are not mapping changes: the components hard-code colours, use a token in the wrong role, or need a component-specific token (the scoped overrides above). The preview extension shows each one; the permanent fix is in the component or its app's token configuration. Full details, owners and evidence: `DEV-FIXES.md`.

| Ref | Owner | Where | Change to |
|---|---|---|---|
| M-11 | Mooncake shared components | `--border-tertiary` on the Mooncake secondary button (`.fortuna-button--secondary`, scoped CSS) | `transparent` on the button in Dark (variable only, hover and focus rules keep working) |
| M-12 | Mooncake shared components | Mooncake switch, off state (`.fortuna-switch__touch-area > span`: track `var(--surface-input)`, knob `var(--surface-action-regular)`) | Dark, off state only: track `rgb(var(--color-surface-panel))` (#292933), knob `rgb(var(--color-content-disabled))` (#64647D). Keep the on, hover and disabled states. |
| M-14 | Mooncake shared components | Disabled button (`.fortuna-button--disabled`: text and border `var(--content-disabled)`; the login dialog also reads `--color-content-disabled` directly) | Dark: `rgb(var(--color-content-tertiary))` (#B0B0C0) for disabled button text and border. Light unchanged. |
| O-1 | SB Offer FE | Odds button: `.theme-dark .odds-button2[data-v-90bf9642]` | `background: var(--color-odd-button-default)`; on hover, `var(--color-odd-button-hover)`. Keep the selected and disabled states. Check Light: its source was not confirmed. |
| O-2 | SB Offer FE | Odds and CTA button borders: `odds-button2`, the premade AKO card odd (`button.ako-card-odd`) and the player props outcome button (`div.outcome-button`), all with … | No visible resting border in Dark (`border-color: transparent`). Keep the hover border (`surface-selected-hover`), the raised/lowered odds borders and the selected state. Check other … |
| O-3 | SB Offer FE | Match card: `.theme-dark .fixture-card` | `linear-gradient(0deg, rgb(var(--color-surface-secondary)) 0%, rgb(var(--color-surface-primary)) 100%)`, darker at the bottom as today. The gradient direction will be reviewed with the … |
| O-4 | SB Offer FE | Bars inside match cards ("Sázky jsou dočasně pozastavené", "Zobrazit další kurzy") | In Dark, one step below the card: `rgb(var(--color-background-base))`. Apply together with O-3. |
| O-5 | SB Offer FE | Match row badges (`.market-badge-button`) | Use the NDS tokens directly: `color/content/offer-badge`, `color/border/offer-badge`, `color/surface/offer-badge`, `color/content/on-offer-badge` |
| O-6 | SB Offer FE | Odds button hover border in Fortuna Light: `.odds-button2:not(--selected):not(--disabled):hover`, and the player props `.outcome-button` hover … | `rgb(var(--color-content-active))`, the secondary brand violet #5507DA in Light. Dark stays yellow (`content-active` is yellow in Dark, so the token works for both themes). |
| O-7 | SB Offer FE | Carousel arrow buttons, previous and next: `.scroll-snap-arrows__btn` (`bg-surface-action-regular`, icon `text-content-primary`), and the homepage hero banner arrows … | Inverted button: background `rgb(var(--color-content-primary))`, icon `rgb(var(--color-content-primary-inverted))`. Dark: white button, black arrow. Light: black button, white arrow. All … |
| B-1 | SB Betting Frontoffice | Active betslip tab icon: `[data-betslip-container-root] :is(.text-surface-brand)`, for example the casino tab icon `<use href="#ic_vegas_line">` | `text-content-active`, i.e. `rgb(var(--color-content-active))`: violet #5507DA in Light, yellow in Dark |
| B-2 | SB Betting Frontoffice | Betslip tab count badge (the number on the active colour) | Text on a `content-active` background: `rgb(var(--color-content-primary-inverted))` (M-7 covers this until the component changes) |
| B-3 | SB Betting Frontoffice | Betslip history detail modal (`betslip-history-detail` MFE, owner to confirm): the line under each leg in the left panel (`border-b border-gm-border-base`) | In Dark, use `rgb(var(--color-border-primary))` (#0E0E11) for this line. Keep the background. |
| A-1 | Ticket Arena FE | Ticket arena cards (`/inspirace/tikety`): `.arena-record` header and `.arena-record-body`, both `bg-background-base` | Use a surface token for the card: `rgb(var(--color-surface-secondary))` #18181E in Dark. Check Light. |
| C-1 | Community | Thread connector lines between avatars, all pieces: straight lines (`.chat-thread__guide::before/::after`, `.chat-thread--with-children.chat-thread--forum::after`, … | `var(--color-border-alpha-20)` for all of them, in both themes, so the shape stays connected: white 20% in Dark, black 20% in Light. In Light, NDS `gm-border-base` is #8888A0, much darker … |
| U-1 | User profile | Profile frame and statistics cards (`/uzivatelsky-profil/<user>/statistics`): `border-border-secondary` on `bg-surface-homepage-hero-container` | In Dark, `var(--color-border-alpha-10)` (white 10%) for these borders. Light can keep `border-secondary`. Note: `surface-homepage-hero-container` is not mapped by the mapper (legacy value … |
| U-2 | User profile | Statistics charts (ticket distribution donut and legend): `USER_STATISTICS_DISTRIBUTION_SEGMENT_COLORS = ["var(--surface-brand)", "var(--surface-brand--hover)", … | Do not use state tokens (hover) as chart colours. For the second series use the brand colour at 35%: `rgb(var(--color-surface-brand) / 0.35)`. Works for FTN, CP and PSK in both themes. … |
| S-1 | Swipe & Bet | Betslip card on `/swipe-and-bet/betslip-offer`: `.betslip` (`bg-surface-secondary`) and the legs inside it | In Dark, the card and its legs use `rgb(var(--color-surface-panel))` (#292933). Keep the dark dividers. |
| Q-1 | MatchMaster | Quiz cards (for example `/bonus/listopadovy-matchmaster`): (a) progress track `.linear-progress-indicator` (`var(--background-progress-bar)`); (b) disabled quiz button … | (a) Dark: track `var(--color-border-alpha-20)`. (b) Both themes, all brands: background `rgb(var(--color-content-tertiary))`, text `rgb(var(--color-content-primary-inverted))`. |
| L-1 | Login dialog | Locked-account screen (`TwoFactorAuthenticationLock`): icon `ic_lock-x_line` with `text-color-secondary-text` (`var(--color-secondary-text)`), and any other element in … | Use the NDS token: `rgb(var(--color-content-tertiary))` (Dark #B0B0C0, Light #64647D), all brands. |
| L-2 | Login dialog | SMS resend line on the 2FA and phone verification screens ("SMS stále nedorazila? Odeslat znovu", "SMS-ul nu a ajuns?…", "SMS poruka nije stigla? Pošalji ponovno") | Keep the production design: the line `rgb(var(--color-content-secondary))`, the link `.resend-link` `rgb(var(--color-content-active))`. Do not use `--color-primary` / `surface-brand` for … |

## 10. Library topics for after the migration

These are recorded only and are not part of this mapping:

- **FTN Light filled offer badge:** previewed as white on `palette/lime/30` #566222. Figma has black on `lime/60` (APCA Lc 38.8). The library values need the same change.
- **Dark ladder and dividers (D01, D02):** `border-tertiary` and the surfaces are darker than legacy.
- **`surface-gradient` direction:** the library has primary at the bottom, which is the reverse of production.
- **Light surface levels:** panel, primary and action are the same white.
- **Contrast:** low-contrast meaning colours and mid-tone badge fills.

## 11. Unchanged


`--border-active`, `--border-btn-disabled`, `--border-highlighted`, `--border-input`, `--border-primary`, `--content-error`, `--content-on-betslip-badge`, `--content-on-brand`, `--content-on-highlighted`, `--content-on-info`, `--content-on-live`, `--content-on-negative`, `--content-on-notification-badge`, `--content-on-positive`, `--content-on-selected`, `--content-on-warning`, `--content-on-win`, `--content-perma-black`, `--content-perma-white`, `--content-placeholder`, `--content-primary`, `--content-primary-inverted`, `--content-secondary`, `--content-tertiary`, `--favorite`, `--info`, `--live`, `--money`, `--negative`, `--negative-hover`, `--positive-hover`, `--warning`, `--win`, `--odd-button-disabled`, `--overlay-error`, `--overlay-info`, `--overlay-navigation`, `--overlay-positive`, `--overlay-tooltip-default`, `--surface-action-regular--hover`, `--surface-active`, `--surface-active-hover`, `--surface-betslip-badge`, `--surface-brand-dark`, `--surface-highlighted`, `--surface-input-error`, `--surface-inverted-bw`, `--surface-nav`, `--surface-notification-badge`, `--surface-panel`, `--surface-selected`

