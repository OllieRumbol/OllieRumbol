# GitHub Profile README — Plan

> **What this document is for:** It answers *how will we build it?* It turns the approved requirements in spec.md into a design, and it is agreed before any code is written.

Status: Approved
Last updated: 2026-12-16

---

## 1. Approach

The profile is one hand-written file, `README.md`, and a folder of images. There is no code to run, no build and no scheduled job, as goal 4 in spec section 3 asks. All words except those in the banner and the buttons are normal text. GitHub shows the page as soon as `README.md` is on the `main` branch.

### 1.1 Options considered

GitHub removes inline styles from a README, so the page cannot use the mockup's CSS.

| Option | Pros | Cons |
| --- | --- | --- |
| Plain Markdown only | The simplest file | No banner, no buttons, and no cards side by side |
| Markdown, with HTML tables for the cards and images for the banner and buttons | Close to the approved design. The words stay text. | GitHub decides the text size, the text colour and most gaps |
| Draw every part as an image | Full control of the look | Breaks spec section 5.2, item 4: the words must be text |

Chosen: Markdown, with HTML tables and images. It is the only option that gives the approved design and keeps the words as text.

---

## 2. Architecture

### 2.1 Files

```
README.md                    The profile itself
LICENSE                      MIT, already there
docs/spec.md                 The requirements
docs/plan.md                 This document
docs/tasks.md                The order of work
docs/design/profile.html     The approved mockup
docs/design/images/          Every image, used by the README and by the mockup
  banner.svg                   New
  button-portfolio.svg         New, and button-portfolio-dark.svg
  button-linkedin.svg          New, and button-linkedin-dark.svg
  button-play-draughts.svg     New, and button-play-draughts-dark.svg
  card-gap.svg                 New. An empty image, 1 pixel wide (section 2.2)
  logistics-uk.svg             Approved
  pagesuite.svg                Approved
  draughts-game-light.png      Approved, and draughts-game-dark.png
  jwt-validator.png            Approved
```

The repository has no `SECURITY.md` or `CONTRIBUTING.md`. It holds no software to report a fault in or contribute to.

### 2.2 How each part is built

Each method was tested on 2026-12-16 with sample text, GitHub's Markdown API and the styles of a live GitHub profile. The tests used Chromium and WebKit (the engine in Safari), at 360 to 1920 pixels wide.

| Part | Method |
| --- | --- |
| Banner | One SVG with no `viewBox`, shown with `width="100%" height="112"`. The text keeps its size at every width. A media query inside the file moves the role line onto two lines when the banner is 540 pixels wide or less. The first line ends after ".NET,", so that both lines fit on the narrowest phone. |
| Link buttons | One SVG for each button and theme, 33 pixels high, inside a link. `<picture>` chooses the light or dark file. All three are on one line of the file, because a line break can put them on separate rows. |
| Headings | Markdown headings: `##` for a section and `###` for a card's name. |
| Cards | Two tables with `align="left"`, each with one cell of `width="400"`, and `<p><br clear="all"></p>` after them. The words inside are Markdown. |
| Space between two cards | `card-gap.svg` with `align="left"` between the two tables. GitHub adds 20 pixels of space beside a left-aligned image. Two cards and the space need a column of 823 pixels. |
| Dates | Inline code, which GitHub shows as a small grey label. |
| Technology names | `React&nbsp;Native`, so that the name does not split over two lines on a phone. |
| Screenshots and job pictures | An `<img>` with `width="100%"` inside a link. The Draughts Game screenshot uses `<picture>` for its dark version. |
| Images that are not links | Inside `<picture>`. Otherwise GitHub makes the image a link to its own file. |

The shape of a pair of cards:

```html
<table align="left"><tr><td width="400">

<a href="..."><img src="docs/design/images/logistics-uk.svg" width="100%" align="top" alt="..."></a>

### Logistics UK

...

</td></tr></table>
<picture><img src="docs/design/images/card-gap.svg" width="1" align="left" alt=""></picture>
<table align="left"><tr><td width="400">

...

</td></tr></table>

<p><br clear="all"></p>
```

The paragraph around `<br clear="all">` must stay. Without it, WebKit puts the next heading on top of the cards when they are stacked. With it, the space after both pairs of cards was correct at all nine widths tested, in both browsers.

### 2.3 Key decisions

| Decision | Choice | Why | Alternatives rejected |
| --- | --- | --- | --- |
| Card layout | Two tables aligned left, with an empty image between them | Side by side on a desktop, stacked and lined up on a tablet and a phone | One table with two columns: never stacks, and each card is 146 pixels wide on a phone. Second table aligned right: shifts to the right on a tablet. |
| Banner | One file that adapts to its own width | Its text never shrinks, so it meets spec section 5.2, item 5. One file to edit. | Two files for wide and narrow screens: the text shrinks or grows between the two sizes |
| Fonts in the SVG files | The viewer's own system fonts, the same list as GitHub | An SVG shown as an image cannot load a font from the web | Put a font in each file: larger files for little gain |
| Image folder | `docs/design/images/` | The approved files are there, and the spec names that path. One copy, so the mockup and the profile cannot differ. | A second folder in the root |
| Card width | 400 pixels for each cell | At a window of 1280 pixels, a browser's scrollbar leaves a column of 831 pixels. Two cards of 400 and the space fit. | 411, which fills the 846-pixel column: the cards touch at 1280 with a scrollbar. With 400, the cards end 23 pixels before the banner's right edge on a wider window. |
| Card heights | The JWT Validator card may be about 58 pixels shorter than the Draughts Game card | It has one paragraph fewer, the dedication. GitHub does not stretch a table. | Add blank lines: leaves an empty space in the card on a phone |
| Automated checks | None in the repository | The page changes rarely and has no code. Goal 4 of the spec rules out a scheduled job. | A CI workflow with a link checker: more to maintain than the page itself |

### 2.4 Design direction

The owner approved the whole page on 2026-12-16. `docs/design/profile.html` shows it. The comment at the top of that file lists each approval.

| Item | Choice |
| --- | --- |
| Signature | The draughts board: the banner's pattern, and small checks in the two job pictures |
| Type | GitHub's own font and sizes. In the banner: the name at 28 pixels, and the role line in a monospace font at 14 pixels, or 13 on two lines. |
| Colour | `#2C2C2A` dark, `#854F0B` brown, `#F1EFE8` cream and `#FAC775` amber. The banner's pattern is the brown at 18% opacity, in squares of 20 pixels. Everything else uses GitHub's colours. |
| Button colours | Light theme: text `#1f2328`, border `#d1d9e0`, background `#ffffff`. Dark theme: text `#f0f6fc`, border `#3d444d`, background `#0d1117`. The solid background keeps a light button readable on a dark page, as spec section 5.2, item 2 asks. |
| Motion | None |
| Content | The exact words in spec section 5.1.1 |

The real page differs from the mockup in these ways, because GitHub controls them:

* The cards have square corners.
* All the text in a card has the same size and colour.
* The gaps are GitHub's own. The spacing rule in the mockup applies only inside the images.

---

## 3. Error handling

Nothing runs, so nothing can fail while the page is shown, except an image or a link. Spec section 5.4 says what must happen in each case.

| Situation | Behaviour |
| --- | --- |
| An image does not load | The browser shows its alt text. The words and links are not images, so they stay. |
| The browser does not use the dark version of an image | It shows the light version, which is readable on a dark page too (section 2.4). |
| A mistake reaches the profile | Revert the pull request. The page goes back to the version before it. |

---

## 4. Security

| Item | Decision |
| --- | --- |
| Secrets | None are needed. The staged files are checked before each commit. |
| Personal details | The page shows only what the spec approves. The PNG files hold no metadata. Checked on 2026-12-16. |
| SVG files | Drawn by this project. They have no script and load nothing from outside. GitHub also serves them with a policy that blocks scripts. |
| Outside services | None. No badge, counter or stats service, so no other company sees who visits. |
| Dependencies | None, so Dependabot has nothing to update. |

---

## 5. Testing

### 5.1 Principles

The repository has no test code (section 2.3). Each check runs while the page is built, and its result goes in the pull request. GitHub shows `README.md` on a branch with the same renderer, so most checks run before the page is public on the profile.

### 5.2 Checks

| # | Check | When | Spec | Defect it catches |
| --- | --- | --- | --- | --- |
| 1 | Every approved word, alt text and link in the spec is in `README.md`, exactly | Before the merge | 5.1.1, 5.2 item 3 | A typing mistake or a lost line |
| 2 | Every link answers with status 200, and the two job links open the right job. The owner opens the LinkedIn link. | Before the merge | 8 | A broken link |
| 3 | Every image loads on the branch's own page on github.com | Before the merge | 5.4 item 3 | A wrong path, or an SVG that GitHub refuses |
| 4 | At 360, 375, 768, 1280 and 1920 pixels, in both themes, in Chromium and WebKit: no sideways scrolling, no parts on top of each other, cards side by side with a gap, or stacked, text size on a phone. At 1280, the browser shows its scrollbar. | Before the merge | 5.2 items 2 and 5 | A layout that breaks on one size |
| 5 | Contrast of the text in the banner and the buttons | Before the merge | 5.2 item 2 | Text that is hard to read |
| 6 | The facts are still true in their sources | On the day of the merge | 8 | An old fact |
| 7 | On the real profile, the banner and buttons show without scrolling | After the merge | 5.2 item 1 | A banner that is too tall |
| 8 | The owner looks at the profile in the GitHub mobile app, in the light and dark themes | After the merge | 5.2 items 2 and 5 | A part that the app shows differently |

---

## 6. Infrastructure and deployment

* **Hosting:** GitHub shows the profile. There are no Azure resources.
* **Cost:** none. The repository is public, and the project uses no paid service.
* **Deployment:** merging a pull request that has `README.md` puts the page live. So `README.md` goes in the last pull request of the build, after the images.
* **The planning documents:** they are merged first. They do not change the profile, because there is no `README.md` yet. The mockup and the five approved images are merged with the spec, which names them. Nothing else in `docs/` is published.
* **Repository setting:** turn on "Automatically delete head branches". It was off on 2026-12-16. The owner turns it on.
* **Branch protection:** none, because the repository has no CI.

---

## 7. Risks

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| The GitHub mobile app shows the cards, the banner or the dark images differently | Medium. It could not be tested before the page exists. | Check 8 straight after the merge. Fix it, or revert the pull request. |
| GitHub changes how it shows a README, and the layout breaks | Low | The words stay readable, because they are text. The owner sees it on the profile and fixes it. |
| The two cards touch when the window is 1252 to 1271 pixels wide, with a scrollbar | Low. Few windows have that width. | Accepted. The cards stay readable. |
| The profile goes out of date | Medium | The spec keeps counts that change off the page. The owner edits it after a job change or a new project. |
