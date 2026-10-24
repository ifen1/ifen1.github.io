# Personal homepage design QA — revision 12

final result: passed

## Latest revision: add CertMoE preprint

- Added CertMoE from arXiv:2610.29395v1, submitted October 21, 2026. Verified its title and seven-author order against the paper; Yudong Gao is the second author. Displayed as `arXiv preprint 2026 · Second author`, without an acceptance claim or CCF-A label.
- Kept SkillReducer first and placed CertMoE second. All eleven existing papers and their relative order remain unchanged. Homepage and publication listing now contain twelve entries, while the eight CCF-A labels and three acceptance News entries remain unchanged.
- Extracted the complete framework diagram from PDF page 5, Figure 3, into `images/research/certmoe.png` (1100 × 339). Original labels and proportions are retained; caption and surrounding prose are excluded. The extracted figure was visually inspected. Summary describes routing containment, induced sub-network prediction stability, three models, two datasets and the certification-coverage trade-off without claiming universal zero violations.
- Build, generated HTML checks and `git diff --check` pass. Browser checks at 1422px and 390px confirm the second-row metadata, working arXiv destination, loaded 1100px image, twelve entries and no horizontal overflow. No layout, font, color or unrelated content changes.
- Evidence: `tmp/design-qa/revision-12/desktop-full.png` and `certmoe-preview.jpg`. The matching second-row crops in `comparison-certmoe.jpg` were opened and visually reviewed against revision 11. Temporary viewport override reset; local preview retained. Deployment status is tracked separately in GitHub Actions.

## Previous revision: SkillReducer first in Selected Research

- Moved the existing SkillReducer entry to the beginning of `_data/research.yml`. All eleven papers remain; the relative order of the other ten papers is unchanged. Both homepage and publication listing use the new order.
- Build and generated HTML checks pass for both listings. Browser confirms SkillReducer is first, with `ICSE 2027 · Accepted · CCF-A · First author`, eleven retained entries and no desktop overflow. Existing news, metadata, typography and image assets remain unchanged.
- Preview opened at `http://127.0.0.1:4000/#research`. Screenshot: `tmp/design-qa/revision-11/skillreducer-first.jpg`; matching first-row crops in `comparison-research.jpg` were opened and visually reviewed against revision 10. Viewport override reset. Deployment status is tracked separately in GitHub Actions.

## Previous revision: SkillReducer accepted to ICSE 2027

- Owner confirmed acceptance on October 20, 2026. Added the newest News row: `Oct 2026 — SkillReducer accepted to ICSE 2027. 🎉`, retaining an individual News label for all three entries.
- Updated SkillReducer from an arXiv preprint to `ICSE 2027 · Accepted · CCF-A · First author` on the homepage and publication listing. Preserved the title, authors, arXiv URL, research image, summary and stable permalink.
- Stored the conference year separately from the 2026 acceptance date. Shared research rendering uses the explicit conference year when present; detail/archive templates distinguish accepted work from published work. Citation now uses ICSE 2027.
- Generated HTML checks pass for eleven retained research entries, eight individual CCF-A labels, three newest-first News entries with 🎉, the exact acceptance date and the accepted-not-published detail page. No aggregate publication-count sentence was added to the homepage.
- Browser checks at 1422px and 390px confirm the new News row, correct SkillReducer metadata and no horizontal overflow. Screenshot evidence: `tmp/design-qa/revision-10/desktop-full.png` and `news-preview.jpg`. `comparison-news.jpg` compares matching News-region crops against revision 9 without resampling; it was opened and visually reviewed.
- Existing typography, black body text, blue links/labels and all research imagery remain unchanged. Jekyll build and `git diff --check` pass. Viewport override reset and local preview retained. Not committed or pushed in this revision.

## Previous revision: individual News labels and celebration

- Each of the two news entries now begins with its own News label and ends with the owner-selected 🎉 emoji. The first label retains the semantic section heading; the second is a matching visual label.
- Desktop rows share label/date/description columns; mobile places News and the date together above the acceptance message. Dates, links and acceptance details are unchanged, with the existing black-and-blue typography retained.
- Browser checks confirm two News labels, two messages ending in 🎉, aligned desktop columns and no desktop/mobile overflow. Source: `tmp/design-qa/revision-8/desktop-full.png`; implementation: `tmp/design-qa/revision-9/desktop-full.png`. Matching focused crops in `comparison-news.jpg` were opened and visually reviewed.
- Jekyll build and `git diff --check` pass. Temporary viewport override reset and local preview retained. Deployment status is tracked separately in GitHub Actions.

## Previous revision: blue accents with black body text

- Restored blue hyperlinks, CCF-A and award labels, plus blue outline/text for Explore research. Kept body copy, paper titles, author lists, dates, venue/role labels, reviewers and copyright pure black; no gray text restored.
- Source: `tmp/design-qa/revision-7/desktop.jpg`. Implementation: `tmp/design-qa/revision-8/desktop-full.png` (1280 × 3550). Before/after comparison uses matching 1280 × 1106 top crops without resampling; `comparison-desktop.jpg` was opened and visually reviewed.
- Read-only browser inspection finds only black `rgb(0, 0, 0)` and blue `rgb(9, 105, 218)` HTML text. Author/date text remains black; hyperlinks and rank labels are blue. Desktop and 390px mobile checks show no horizontal overflow.
- Layout, font sizes, images and content remain unchanged. Jekyll build and `git diff --check` pass. Preview server restarted after its previous process stopped; temporary viewport override reset. This revision is local only, not committed or pushed.

## Previous revision: all text black

- Changed all HTML text to pure black, including body copy, author lists, dates, venue/role labels, CCF-A labels, award labels, reviewers, footer and hyperlinks. Paper figures and the portrait remain unchanged.
- Replaced the blue CTA fill/white label with a white button, black border and black label so its text also meets the owner's all-black request without losing contrast. Hover uses a light background; focus outline is black.
- Source: `tmp/design-qa/revision-7/desktop-before.jpg`; implementation: `desktop.jpg`, both 1407 × 1106 at a 1422 × 1106 CSS viewport, DPR 1. Comparison canvas preserves 1:1 density and pads the omitted scrollbar strip.
- Combined full-view `comparison-desktop.jpg` and focused `comparison-text.jpg` were opened and inspected together. Typography, dimensions, imagery and copy remain unchanged; the black text and outlined CTA are intentional color overrides requested by the owner.
- Read-only browser inspection of every direct-text element in main/footer finds exactly one text color, `rgb(0, 0, 0)`, with no non-black elements. Button text is black on white. Authors and reviewers remain black at 390px; desktop and mobile have no horizontal overflow.
- Local Inter fonts loaded; browser console has no errors. Jekyll build and `git diff --check` pass. No actionable P0/P1/P2 findings. No commit or push performed.

## Previous revision: remove duplicate identity labels

- Removed the top-left wordmark/header and the separate second-year CSE identity label. The hero introductory paragraph still states the current year, program, full university name and adviser.
- Reduced the hero name from 42px to 34px on desktop, 35px to 30px at 390px, and 32px to 28px at 320px. Removed the unused header/wordmark/eyebrow CSS; no empty header spacing remains.
- Source: `tmp/design-qa/revision-6/desktop-before.jpg` (1407 × 1106). Implementation: `desktop.jpg` (1407 × 1106), at a 1422 × 1106 CSS viewport and DPR 1. Full implementation capture is 1407 × 3548.
- Full-view `comparison-desktop.jpg` and focused `comparison-hero.jpg` place before and after together at 1:1 density with scrollbar-strip padding only. Both were opened and visually inspected. `mobile-top.jpg` was also inspected; mobile full-page capture is 375 × 7706 at 390 × 844 CSS pixels.
- Typography is quieter without duplicate labels; Inter weights and body size are unchanged. The existing hero grid, image proportions, colors and copy remain intact. Removing the header intentionally moves the page upward; no clipped image, collision or unwanted blank region remains.
- Browser checks at 1422, 390 and 320px confirm the name sizes above and no horizontal overflow. Console has no errors. Generated HTML retains the second-year introduction, one main name heading and eleven research entries, with no wordmark/header/eyebrow.
- Jekyll build and `git diff --check` pass. No actionable P0/P1/P2 finding. No commit or push performed.

## Previous revision: streamlined homepage and updated academic details

- Updated hero, introductory paragraph and page description to second-year Ph.D. student.
- Added ICLR, AAAI and WWW under Conference Reviewer; Reviewer/Sub-reviewer distinctions remain unchanged.
- Removed the Research/Publications/Honors header navigation. The wordmark, Explore research button, scholar, GitHub, email and Back to top remain functional.
- Added owner-confirmed April 2026 CCS acceptance news, phrased consistently with the existing NeurIPS news: `Apr 2026 — PathMark accepted to ACM CCS 2026.` Both desktop date columns share x=260.5px and description columns share x=356.5px.
- Removed the bottom Paper/Project action links from every research row. Paper titles and images still link to their original paper destinations.
- All eleven paper descriptions now render as plain text at weight 400. Bold author names, starred correspondence labels and venue metadata remain intact.
- Source: `tmp/design-qa/revision-5/desktop-before-full.jpg` (1407 × 4030). Implementation: `desktop-full.jpg` (1407 × 3657), captured at a 1422 × 1106 CSS viewport and DPR 1.
- The full-view `comparison-desktop.jpg` and focused `comparison-news-research.jpg` combine before/after at 1:1 density with scrollbar-strip padding only; both were opened and visually reviewed. `desktop-bottom.jpg` verifies the updated review list and intact certificate. `mobile-top.jpg` was opened to inspect responsive copy and news.
- Typography: only description emphasis removed; existing Inter scale retained. Spacing/layout: rows compact naturally after removing action links, and news uses aligned two-row grid columns. Colors/tokens: unchanged. Image quality: all eleven real research images and the avatar retained. Copy/content: all requested details and removals verified.
- Browser checks at 1422, 390 and 320px show no horizontal overflow. All twelve homepage images load with positive natural widths after scrolling. Console error check returns no errors. Mobile full-page evidence is 375 × 7831 at a 390 × 844 CSS viewport.
- Explore research and Back to top tested successfully. Generated homepage and publications HTML retain eleven entries and two starred corresponding-author markers, with no action links or bold description elements. Real Jekyll build and `git diff --check` pass.
- No actionable P0/P1/P2 findings. Earlier lazy-load screenshot omissions were resolved by scrolling and recapturing before final comparison. No commit or push performed.

## Previous revision: ICTC certificate image

- The owner explicitly supplied and selected the ICTC 2024 Best Paper Award certificate as the privacy paper's image. Original JPEG copied unchanged; SHA-256 equality verified.
- All eleven research entries now include images on the homepage and publication page. The ICTC entry uses the same image/text layout, with descriptive certificate alt text and the complete uncropped certificate.
- Source layout evidence: `tmp/design-qa/revision-4/desktop-before-full.jpg` (1407 × 4026), from revision 3. Implementation: `desktop-full.jpg` (1407 × 4050), at a 1422 × 1106 CSS viewport and DPR 1.
- Matched end-of-page comparison uses the last 1106px of each capture, with 1:1 density and white padding for the 15px omitted scrollbar strip. Combined full-view evidence `comparison-desktop-bottom.jpg` and focused evidence `comparison-ictc.jpg` were opened and visually inspected together.
- Fonts, colors, metadata and summaries remain unchanged. The ICTC row now uses the established image column; the certificate's proportions, border, author names and signatures remain intact. No clipping or new layout issues.
- Browser checks at 1422px and 390px confirm the certificate loads at 1763 × 1280 natural dimensions and there is no document overflow. Browser console has no errors. Jekyll build and `git diff --check` pass.
- No remaining missing-image finding, no new actionable P0/P1/P2 finding. Temporary viewport override reset; preview retained. No commit or push performed.

## Previous revision: correspondence markers

- Removed the CCF-A authorship-count sentence from both homepage and publication page; individual paper CCF-A labels remain.
- CM-EVS and SODA now show bold `Y. Gao` with a superscript `*`; their `* Corresponding author` legends are also bold (browser-computed weight 700).
- Source: `tmp/design-qa/revision-3/desktop-before.jpg`, the previous revision at 1407 × 1106 pixels.
- Implementation: `tmp/design-qa/revision-3/desktop.jpg`, also 1407 × 1106, captured from a 1422 × 1106 CSS viewport at DPR 1. Full-page image is 1407 × 4026.
- Combined full-view comparison `comparison-desktop.jpg` and focused comparison `comparison-authorship.jpg` were opened together and inspected at 1:1 density with scrollbar-strip padding only.
- Typography, image treatment, colors and copy are unchanged apart from the requested sentence removal and correspondence markers. Row spacing moves upward naturally by the removed note's height; no clipping or alignment regression observed.
- Homepage and publication-page generated HTML checks confirm two bold starred author names, two bold correspondence legends and eleven retained research entries. Real Jekyll build and `git diff --check` pass.
- Browser checks at 1422px and 390px show no overflow and confirm the sentence is absent. Screenshot evidence is saved under `tmp/design-qa/revision-3/`; the temporary viewport override was reset.
- No new actionable P0/P1/P2 findings. No commit or push performed.

## Previous comparison target

- Existing GitHub Pages Jekyll website, light academic portfolio. Latest explicit user instructions supersede the first concept's large typography and section structure.
- Source visual truth: `tmp/design-qa/revision-2/desktop-before.jpg` (previous implementation, 1407 × 1106), grounded in the first selected concept at `/Users/grand/.codex/generated_images/019f73cc-c187-7a11-a44e-0dd2cff40af2/exec-ffe818c3-183f-4445-88e3-2365a5c95647.png` (1422 × 1106).
- Implementation: http://127.0.0.1:4000/.
- Implementation screenshot: `tmp/design-qa/revision-2/desktop.jpg` (1407 × 1106).
- State: homepage at top, light theme, loaded local Inter fonts, no authentication.
- CSS viewport: 1422 × 1106, DPR 1. Full-page capture: 1407 × 4067. Browser omits a 15px scrollbar strip.
- Comparison uses 1:1 pixel density, with white padding for the omitted scrollbar strip; no stretching or resampling.
- Full-view comparison opened and inspected: `tmp/design-qa/revision-2/comparison-desktop.jpg` (2844 × 1106; before left, revision right).
- Focused comparisons opened and inspected: `comparison-hero.jpg` and `comparison-research.jpg`, in the same directory.
- Additional browser evidence: `mobile-full.jpg` (390 × 844 CSS viewport; 375 × 8235 capture), `tablet-full.jpg` (1024 × 900 CSS viewport), and `desktop-bottom.jpg`. Mobile top and desktop bottom were opened for visual inspection. The restored TCE row was visually inspected in `tce-row.jpg` after integrating the owner-supplied PDF.

## Findings

No actionable P0/P1/P2 findings remain in the revised layout.

- Earlier missing-ICTC-image finding resolved in revision 4 using the owner-selected award certificate. TCE's Figure 2 is included from the owner-supplied PDF. No missing research images remain.

## Required fidelity surfaces

| Surface | Result | Assessment |
| --- | --- | --- |
| Fonts and typography | Passed | Inter only, using 400/600/700 weights. Desktop name reduced 72→42px, section heading 38→25px, research title 23→19px, body consistently 16px. Mobile name 32–35px, titles 18px. Original education text is readable, not oversized. |
| Spacing and layout | Passed | 1120px maximum shell, 280px square portrait, 320px image column, 32px research gap, thin separators. All eleven papers share one research renderer rather than a separate compact publication list. Mobile stacks rows without clipping. |
| Colors and tokens | Passed | Existing white, navy, blue, muted gray and thin gray rules retained. No new gradients, cards or shadows. |
| Image quality | Passed | Requested anime avatar preserves recognizable appearance and square composition without extra zoom/cropping. Ten authentic research figures retain complete diagrams; no generated scientific placeholders. All eleven homepage images load with nonzero natural width after scrolling. |
| Copy and content | Passed | Original HKUST/adviser, China University of Petroleum and William & Mary biography restored. Experience & Education, separate Selected Publications, and CV removed. Exactly three requested honors remain. Eleven selected papers and seven CCF-A labels preserved; authorship and preprint/accepted status remain explicit. |
| Responsive layout | Passed | 1422, 1024, 390 and 320 CSS-pixel widths show no document overflow. At 320px the final navigation edge is 285px, inside the shell. All three navigation links remain 44px high. |
| Accessibility | Passed | Meaningful image alt text, semantic headings, skip link, visible keyboard focus, reduced-motion override, and 44px mobile link targets. |
| Asset integrity | Passed | No hand-drawn replacement SVG, code art, generic illustration or unrelated diagram used for research. Provenance documented in `research-assets.md`. |

## Comparison history

1. Previous implementation: user identified oversized type, duplicate publication formats, unwanted experience/CV and extra honors. These are the authoritative revision findings, not an instruction to preserve the old visual sizes.
2. Revised implementation: name, headers, titles and body were rescaled; original education was moved into the hero; portrait replaced by the requested generated edit; publications unified into research rows; honors reduced to three; experience and web CV removed.
3. Missing-asset check: TCE and ICTC originally referenced unavailable images. Fixed before handoff by removing nonexistent image references and rendering clean text-only research rows. No blank image boxes or broken asset URLs remain.
   - Subsequent owner-supplied TCE PDF: restored the complete page-4 Figure 2 and replaced its generic summary with the actual DEST method description. Final browser capture `tce-row.jpg` confirms the figure, metadata and summary render together. ICTC alone remains text-only.
4. Post-fix combined full-view, hero and research comparisons were opened and visually reviewed. Mobile top and desktop bottom were also inspected. The smaller typography, authentic image treatment, education biography and requested content structure are deliberate deviations from the original concept.

## Interactions and validation

- Research and Explore research reach `/#research`.
- Honors reaches `/#honors`; all three honors are present and visible at the document end.
- Publications opens `/publications/` with eleven research rows using the same renderer.
- Wordmark returns home; Back to top returns to the main anchor.
- Keyboard Tab after reload reaches Skip to content with a solid visible outline.
- Browser console error check returns no errors.
- All eleven homepage images report complete loading with positive natural widths after scrolling; the updated 390px mobile view has no broken images or horizontal overflow.
- Static local-link/asset checks pass on homepage and publication page.
- The generated `/cv/` route is absent; CV, Experience & Education and Selected Publications are absent from current homepage navigation/content.
- Seven CCF-A labels, eleven entries, restored education text and exactly three honors verified in generated HTML.
- Real Jekyll 3.10 build succeeds with the existing GitHub Pages dependencies. Existing nonfatal Faraday retry warning remains.
- `git diff --check` passes.
- No commit, push or public deployment performed. Preview remains local.

## Remaining test gaps

No separate phone hardware, screen-reader session or 200% browser-zoom test. Responsive browser widths and keyboard focus were tested. The ICTC image is now the real certificate selected by the owner, rather than a technical method diagram.

## Implementation checklist

- [x] Restore original education biography to homepage.
- [x] Remove experience section, separate publication section and CV.
- [x] Keep exactly the three requested honors.
- [x] Unify all eleven publications as research entries.
- [x] Replace portrait with a recognizable anime-style edit.
- [x] Reduce and unify typography.
- [x] Build, test responsive navigation, check links and image loading.
- [x] Review combined and focused visual evidence.

## Local preview

Run from the site directory:

```sh
PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH BUNDLE_PATH=vendor/bundle bundle exec jekyll serve --host 127.0.0.1 --port 4000
```
