# GitHub Profile README — Tasks

> **What this document is for:** It answers *what do we do next?* It splits the approved design into small, verifiable steps and tracks progress against them.

Last updated: 2026-12-17

## Phase 1 — Build and publish the profile

Goal: `https://github.com/OllieRumbol` shows the approved profile, and every check in plan section 5.2 has passed.

The repository has no test code (plan section 2.3). Scripts that run the checks stay out of the repository. Each pull request holds the results, with the widths, themes and browsers they cover.

- [x] **T1 — Draw the banner, the buttons and the spacing image**
  - Refs: spec 5.1.1 items 1 and 2, spec 5.2 items 2 and 5, plan 2.1, plan 2.2, plan 2.4, plan 4, plan 5.2 check 5
  - Depends on: the three planning documents, the mockup and the five approved images are on `main` (plan 6)
  - Done when:
    - The eight new files in plan 2.1 are in `docs/design/images/`: the banner, six button files and `card-gap.svg`.
    - The banner shows the exact words in spec 5.1.1 item 1, and looks like the mockup at 846 and 293 pixels wide. No text is cut off at 278 pixels.
    - Plan 5.2 check 5 passes: the text in the banner and in all six button files has enough contrast.
    - The light buttons are readable on a dark page.
    - The SVG files have no script and load nothing from outside.
    - "Automatically delete head branches" is on. The owner turns it on (plan 6).
  - Verify: `git grep -nEi "<script|<image|<foreignObject|href=|@import|url\(['\"]?(http|//)" -- "docs/design/images/*.svg"` finds nothing. `git ls-files docs/design/images` lists 13 files. `gh api repos/OllieRumbol/OllieRumbol --jq .delete_branch_on_merge` returns `true` after the owner's step.
  - Notes:
    - Differences from the spec, the plan and the mockup: none that need an answer. The banner is 112 pixels high (plan 2.2). The mockup is 108 on a desktop and 129 on a phone. The space between the lines of text is the mockup's: 25 pixels, and 21 between the two role lines on a phone.
    - For T2: the three buttons and two spaces are 276 pixels wide. The narrowest column tested is 278, so use one space between them and no margin.
    - For T3, from the review: in the GitHub mobile app, check that the banner shows one layout, not two on top of each other.
    - Evidence: pull request #4.

- [x] **T2 — Write `README.md` and publish it**
  - Refs: spec 5.1.1, spec 5.2, spec 5.3, spec 5.4, spec 8, plan 2.1, plan 2.2, plan 2.3, plan 2.4, plan 4, plan 5.2 checks 1 to 6, plan 6
  - Depends on: T1
  - Done when:
    - The page uses the drawings the owner approved on 2026-12-17: `picktime.svg`, the two whiteboard files and the six skill pieces. `logistics-uk.svg` and `pagesuite.svg` are deleted.
    - The new SVG files have no script and load nothing from outside.
    - `docs/design/profile.html` shows the page in spec 5.1.1, and has no experience section. The comment at its top lists the approvals of 2026-12-17.
    - `README.md` has every part in spec 5.1.1, in that order, with the exact words, links and alt texts.
    - Plan 5.2 checks 1 to 5 pass on the branch, using the HTML that GitHub makes from it.
    - Plan 5.2 check 6 passes on the day of the merge.
    - The owner has opened the LinkedIn link, and it shows their profile. This is an owner step.
    - The owner has seen pictures of the real page at desktop and phone width, in both themes, and approved them. The merge makes the page public.
    - The title and description of pull request #5 match the new page.
  - Verify: `gh api "repos/OllieRumbol/OllieRumbol/readme?ref=<task branch>" -H "Accept: application/vnd.github.html"` returns the page. `git ls-files docs/design/images` lists 19 files. The `git grep` command in T1 finds nothing. Run plan 5.2 check 3 on the branch's page on github.com. Run the other checks on the HTML, with the styles of a live GitHub profile and each image path changed to the branch's raw address.
  - Notes:
    - On 2026-12-17 the owner chose cards without borders, and a page with projects first and no experience section. The spec and the plan changed with it. `card-gap.svg` from T1 is deleted, because nothing uses it.
    - The owner approved the pictures of the real page on 2026-12-17, with a new opening line.
    - Plan 5.2 check 6 passed on 2026-12-17. If the merge is on a later day, run it again first.
    - For T3: in a 360-pixel window on a desktop computer, the scrollbar moves the third button to a second row. Phones from 360 pixels show all three on one row.
    - Evidence: pull request #5.

- [ ] **T3 — Check the live profile**
  - Refs: spec 5.2 items 1, 2 and 5, spec 5.4 item 4, spec 8, plan 3, plan 5.2 checks 7 and 8, plan 7
  - Depends on: T2, merged
  - Done when:
    - Plan 5.2 check 7 passes on the live profile.
    - The owner has looked at the profile in the GitHub mobile app, in the light and dark themes (plan 5.2 check 8). Each fault is fixed, or the owner accepts it.
    - In the app, each picture is above its words, the banner shows one layout, and the owner can read every word on the whiteboard and the skill pieces without zooming.
    - Every item in spec 8 is true.
  - Verify: `gh api repos/OllieRumbol/OllieRumbol/readme --jq .path` returns `README.md`. Open `https://github.com/OllieRumbol` at 1280 × 800, signed out, and run plan 5.2 check 7. The owner does plan 5.2 check 8 on a phone.
  - Notes:
    - Plan 5.2 check 7 passed on the live profile on 2026-12-17, signed out, in both themes: the buttons end 390 pixels down, and the window is 800 high.
    - Plan 5.2 check 8 is open. On 2026-12-17 the owner looked in the GitHub mobile app, and the README was not on the profile there. GitHub's documentation does not say if the app shows a profile README. Next step: the owner opens another profile that has a README in the app, to see if the app shows any.
    - Every item in spec 8 passed in browsers on the live profile on 2026-12-17. Nothing on the page changed.
    - Evidence: pull request #6.
