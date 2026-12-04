# Homepage: Squarespace setup guide

Design: Deep teal colours, Instrument Serif headings with Manrope body text, dark hero.

## What moves

- **Hero:** the headline lines rise in. The letters of "complexity" start scattered and settle into place. The background network drifts loosely on the left and locks into a grid on the right, and dots near your cursor snap into the grid too.
- **Problems I'm solving:** cards fade in as you scroll. On hover a card lifts, its image zooms gently and the arrow slides.
- **Design system:** the specimen on the right is live. Click a colour swatch to retheme the buttons and the field. You can type in the field. Result numbers count up if you put real numbers in `data-count`.
- **Selected explorations:** images zoom on hover and the "Explore project" underline moves.
- **7+ years:** "7+" and "30+" count up as they come into view. Timeline rows highlight on hover.
- **Skills:** the icons draw themselves line by line. Tiles turn teal on hover.
- **Quote:** the words come into focus one by one.
- **Footer:** "Copy email" changes to "Copied".

Everything respects the reduced motion setting: if a visitor has it turned on, the page appears without animation. The network pauses when the hero is off screen.

## Files

| File | Where it goes |
|---|---|
| `00-header-code-injection.html` | Code Injection > **Header** (once) |
| `08-footer-code-injection.html` | Code Injection > **Footer** (once) |
| `01-hero.html` | Code block, section 1 |
| `02-problems.html` | Code block, section 2 |
| `03-design-system.html` | Code block, section 3 |
| `04-explorations.html` | Code block, section 4 |
| `05-experience.html` | Code block, section 5 |
| `06-skills.html` | Code block, section 6 |
| `07-quote-footer.html` | Code block, section 7 |
| `preview.html` | The whole page in one file, to open in a browser and check. Don't paste this one. |

## Steps

1. **Duplicate your home page first** (Pages > ⋯ > Duplicate) and build on the copy.
2. Open **Website > Pages > Custom Code > Code Injection**. (Older dashboards: Settings > Advanced > Code Injection.) Paste the header file into **Header** and the footer file into **Footer**. Save.
3. On the page, add a **blank section**, then **Add block > Code**. Paste `01-hero.html`, set it to HTML and turn **Display source** off.
4. Stretch the code block to the **full width** of the section grid.
5. Repeat for each section file, in order, each in its own new section.
6. Exit the editor and preview. Code blocks often show grey placeholders while you're editing.

The header file removes Squarespace's padding around these sections, so colours run edge to edge. It also hides the native header and footer on this page, because the hero has its own nav. Delete the two lines under "hide Squarespace's header" if you want to keep them.

JavaScript in code blocks and code injection needs a plan that allows it (Core / Business or higher).

## Swap in your content

- **Images:** upload an image to Squarespace (any page or Files), copy its URL, and paste it into `src=""` on that card's `<img>`. Until then the card shows its label. Wide images around 1600×1000 work best.
- **Links:** change each `href` (for example `/dmv-payment-automation`) to your real project pages.
- **Email:** replace `YOUR@EMAIL.COM` in the hero (1 place) and the footer (3 places).
- **Instagram:** replace `YOUR-HANDLE` in the hero and the footer.
- **Résumé:** `/resume` in the footer. Point it to your PDF link.
- **Placeholders in [brackets]:** project four, the design system's problem sentence and result numbers, the timeline years and your other tools.
- **Design system numbers:** to animate a number, put it in `data-count`, for example `<b data-count="120" data-suffix="+">120+</b>`.

## Changing colours or fonts later

All colours are variables at the top of `00-header-code-injection.html` (`--my-accent`, `--my-glow` and the rest). Change a hex value there and every section updates.
