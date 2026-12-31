# Crack the Code with Nia and Ren

Website for the free Crack the Code math adventure series, published with GitHub Pages.

## How the site is built
- Everything lives in `index.html`. Pages switch by the link's ending, for example `#episodes`, `#grade-2` or `#grade-2-episode-1`.
- Episode links (video, Adventure Companion, TPT pack, Pre-Check, Post-Check, Extra Practice) are in the `config` block near the bottom of `index.html`. An episode page shows its steps once its `video` link is filled in, and shows "Coming soon" until then.
- Each episode page's header picture is in `assets/headers` (for example `g2e1.jpg`). The same picture is saved in the Studio as `G2E01_Header.jpg` in that grade's Publish folder.
- Standards for each episode are in `EP_STANDARDS` in `index.html`.
