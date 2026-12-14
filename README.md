# FoldPress

[Open the editor](https://kavaykhurana.github.io/FoldPress/) · [See the sheet](walkthrough/01-editor.png) · [Read a page](walkthrough/02-reading.png) · [Switch to Letter](walkthrough/03-letter.png)

Turn eight ideas into a pocket book on a single sheet of paper. A teacher making a field guide can write in reading order without working out which pages need to print upside down.

## Try it in a minute

Open index.html directly in a modern browser. No dependencies, build, account or network required.

1. Select the top left panel. It edits page five. Change the title and switch to Read booklet to see the upright result.
2. Move it earlier. Both the illustration and text move. Undo, then add enough line breaks to exceed the panel. Export stops and identifies the overflowing page.
3. Switch to A4 or US Letter. Save PNG or use Print / PDF. Follow the instructions under the sheet to cut and fold it.

## How it works

The editor keeps eight pages in reading order. A canvas transform places 5, 4, 3, 2 rotated 180 degrees over 6, 7, 8, 1. The book view uses the same page renderer without rotation. The print canvas adds a dashed center cut between the inner folds. Its dimensions are 3508 × 2480 or 3300 × 2550 pixels. Use landscape and fit to printable area on printers with margins.

Drafts use local browser storage. Images are resized locally. Large images can exhaust browser storage, so heed the warning and export before closing. The PNG is a finished sheet, not an editable backup. Custom fonts, physical printer calibration and full multilingual typesetting remain outside this prototype.

## Evidence and credits

Browser tests covered editing, page movement, undo, blocked overflow, draft recovery and both export sizes. An early version tied some illustrations to sheet positions. Moving a page exposed the problem. The final renderer uses the illustration stored with the page. No physical print trial or user study is claimed.

Built with OpenAI Codex for the Silicon Valley Buildathon. AI generated the implementation, sample text, canvas artwork, documentation and automated checks. The example is original and uses no external art or libraries. This is an independent project.
