# Wedding palette: project notes

Context for anyone (or any AI session) picking this up. The site is `index.html`, deployed by GitHub Pages from main at https://annagingle.github.io/wedding-palette/. To change the site: edit index.html, commit, push to main; Pages updates in a minute or two.

## The wedding
- Columbia Yacht Club, Monroe Harbor, Chicago
- Labor Day weekend, black tie, evening
- Bride's gown: champagne and white (fixed reference; whites/creams reserved for her)

## Current palette: Capri Brights
- Warm cream #FBF8F0, base ~50%
- Butter yellow #F6E5A1, primary ~25% (lightened from #F3DE8A on request)
- Sky blue #87C5DF, secondary ~10%
- Dark capri #1A5E96, anchor ~5% (navy was rejected as too dark and boring for summer)
- Leaf green #7E9D6B, greenery ~5% (added for plants)
- Rattan #C9A87A, texture ~5%

## Attire decisions
- Bridesmaids: all yellow, each picks her own shade from a six-yellow menu (butter, lemongrass, daffodil, sunbeam, marigold, citron; nothing close to white). Patterns are ok if mainly these yellows; the print's ground (background color) is never white or ivory. Any silhouette, duplicates fine.
- Mothers: exactly three mothers, three options, each claims her own: light blue #94C6E5, Capri blue #2E7EC2, dark capri #1A5E96. One hue stepped light to dark so any combination coheres. MOB picks first.
- Groom, groomsmen, fathers: black tuxedos, white shirts, black bow ties; color only in boutonnieres/pocket squares.
- Flower girl: cream with butter sash. Ring bearer: formal, simple butter or blue accessory.
- A dress code section on the page covers black tie once; role cards still repeat it (user said not to remove the repeats yet).

## History, briefly
- Started from the user's Pinterest Riviera board: butter + French blue + cream (Riviera Coastal).
- A handoff file from another AI documented The Knot's 15-step color process and a blue-green "botanical lakefront" worked example; the page walks all 15 steps and keeps that palette as an archived alternate.
- Palette iterations: Riviera Coastal → botanical lakefront (rejected) → back to Riviera → Capri Brights (current). Navy and teal anchors are archived alternates on the page.
- Two gown photos from The Bride and Groom (Columbus, MS) are embedded as examples: mint/yellow jacquard (bridesmaid pattern example) and deep blue jacquard (mothers' darkest option).

## Still to do in the real world (also on the page's checklist)
- Hold every yellow and the pale blues against the actual gown in daylight and flash
- Evening-light test on the ship for dark capri next to black tuxedos
- Collect first/second choices and photos from maids and mothers before any orders
- Venue walkthrough for rooms and deck lighting

## Dress search page
- `dress-search.html` ("Finding your dress: notes from Anna") holds plain language search tips for moms and bridesmaids. It is linked from the bottom of the dress guidelines section on `outfits.html` and links back only to `outfits.html`. The same tips live in the Claude doc "Searching for dresses online".

## Moms' example photos on outfits.html
- A wide row (`.photos.wide`) holds group examples: `mom-light-capri-trio.jpg` (light capri, also called silver capri) and `mom-capri-collage.jpg` (capri blue, replaced the "Coming soon" tile).
- The row of single dresses below it gained `mom-dark-capri-lace.jpg` as a second dark capri example.

## Social preview
- `outfits.html` has Open Graph tags pointing at `social-preview.png`, a plain capri blue (#2A7FBF) swatch, so link previews show the swatch and not a photo from the page.

## Paper goods palette page
- `paper-goods.html` is a standalone page with three paper goods options. It is not linked from any other page and links to none, on purpose.
- Same in all three: capri blue #2A7FBF for large text and monograms (4.1 to 1 on cream, large text only), dark capri #175482 for small text (7.5 to 1 on cream; deeper than the outfits page's #1A5E96), warm cream #FBF8F0 paper.
- Options differ by stripe color (pinstripes, striped decor, website): 1 capri blue, 2 sky blue #87C5DF, 3 butter #F6E5A1. No option chosen yet.
