# UDS colour migration: v2 fix package

**Date:** 3 Dec 2026
**Compared with:** the October delivery, which was the mapping table `NDS_Sportsbook_to_Canonical_Colour_Token_Mapping_Final` (11 Oct 2026) and the CDN `uds-mapper` `1dc73a7a75e7.css` built from it
**Brands and themes:** Fortuna (FTN), Casa (CP) and PSK, in Dark and Light
**Token values:** NDS / Tokens / Variables library, version 2416477373548507558 (31 Oct 2026)

## What is in this package

| File | What it is | Who it is for |
|---|---|---|
| `01_mapping/NDS_Colour_Token_Mapping_v2_2026-12-03` (.md, .csv, .xlsx) | The full mapping table, one row per legacy variable (188 rows): the October target, what the October mapper built, the v2 target, FTN values for legacy, October and v2, and the scoped overrides | UDS mapper owners, token owners |
| `01_mapping/NDS_Colour_Token_Mapping_v2_changes-only_2026-12-03` (.md, .csv, .xlsx) | Only what changes compared with October, plus the scoped overrides | Everyone who needs the short version |
| `02_DEV-FIXES.md` | Every fix, grouped by owning team, with the exact selector, today's value, the change and the evidence | Development teams |
| `03_extension_Fortuna-Theme-Preview-v3.44.0.zip` | Chrome extension that previews every fix on the live sites, with a colour diagnostic | Developers, testers, product owners |
| `04_comparisons/` | Before and after images for the fixes | Reviewers |
| `05_COVERAGE.md` | Every rule in the extension and the fix-list item that covers it (42 of 42) | Reviewers |

## What changed since October

| Change | Count | Where |
|---|---|---|
| Mapping target replaced | 3 | mapping table, "Changed" |
| Marked for retirement in October, but still used, so mapped | 12 | mapping table, "Changed (retire to mapped)" |
| October target right, but the October mapper did not implement it | 7 | mapping table, "Implementation fix" |
| New mappings | 23 | mapping table, "Added" |
| Variables the mapper must pass through with their production value | 67 | mapping table, "Kept (pass-through)", DEV-FIXES M-6 |
| Scoped overrides: the global mapping stays, but specific components use another token | 22 on 16 variables | mapping table section 7a, changes-only table |
| Component fixes (hard-coded colours, tokens in the wrong role) | 21 | DEV-FIXES, mapping table section 9 |
| Token build fixes | 4 | DEV-FIXES T-1 to T-4 |

**No global mapping target changed after 26 Nov.** Everything found in testing since then is either a scoped override or a component fix.

## The three rules behind most fixes

1. **Pass-through (M-6).** The mapper replaces the production Mooncake file, which declares 193 variables, but declares only 116 itself. Every variable it does not map must keep its production value, or the colour renders transparent.
2. **The dark grey ladder changed.** In legacy Dark, borders and dividers were as light as the surfaces or lighter (#3B3B44, #2E2E38). In NDS Dark they are darker than the surfaces (#141419, #0E0E11). A one-to-one name mapping keeps the names right but loses the visible lines, so several components need a scoped token.
3. **A fill token is not a text token.** Legacy `--color-primary`, `surface-brand--hover` and `content-disabled` are used both as fills and as text or chart colours. Mapped to NDS fill tokens, text becomes unreadable on some brands. Text uses `content/active`, `content/secondary`, `content/tertiary` or `content/money` instead (M-13, M-15, L-2, U-2, M-14).

Every fix was checked for FTN, CP and PSK, in Dark and Light. Where a value is the same for all brands, the fix applies to all brands.

## How to use the extension

1. Remove any other theme preview extension in `chrome://extensions`.
2. Unzip `03_extension_Fortuna-Theme-Preview-v3.44.0.zip`, turn on **Developer mode**, click **Load unpacked** and select the `Fortuna-Theme-Preview-v3.44.0` folder.
3. On ifortuna.cz, casapariurilor.ro or psk.hr (including test hosts), choose **Off** for today's site, **October** for the October mapper, or **Round 3** for this package.
4. To find where a colour comes from, right-click the element and choose **Diagnose colours of this element**. The README inside the extension explains the report.

The extension's CSS uses preview-only techniques. Implement each fix as written in `02_DEV-FIXES.md`, not by copying the extension's selectors.

## Open items

- **2FA SMS resend line (L-2):** on the test environment the whole line uses the brand colour, but production code colours only the link. The cause on the test build still needs a diagnostic report from that environment.
- **"Email sent" illustration (`cic_mail_sent`, Casa and PSK):** the four text lines on the letter are white on white in the exported SVGs; Fortuna's are black. This is an image asset from the icon API and must be fixed in the Figma source and re-exported. It is not covered by the extension or DEV-FIXES.
- **Disabled buttons in Light (M-14):** reported as fainter in both themes, but in Light the NDS value is already slightly darker than legacy. Waiting for a Light screenshot.
- **After the migration (design system, not part of this package):** the dark divider ladder, a static surface step between `surface/secondary` and `surface/primary`, an inverted surface token for white or black buttons in Dark, and the FTN Light filled offer badge values.
