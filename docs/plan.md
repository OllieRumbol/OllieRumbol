# GitHub Profile README — Plan

> **What this document is for:** It answers *how will we build it?* It turns the approved requirements in spec.md into a design, and it is agreed before any code is written.

Status: Approved
Last updated: 2026-12-17

---

## 1. Approach

The profile is one hand-written file, `README.md`, and a folder of images. There is no code to run, no build and no scheduled job, as goal 4 in spec section 3 asks. All words except those in the banner and the buttons are normal text. GitHub shows the page as soon as `README.md` is on the `main` branch.

### 1.1 Options considered

GitHub removes inline styles from a README, so the page cannot use the mockup's CSS.

| Option | Pros | Cons |
| --- | --- | --- |
| Plain Markdown only | The simplest file | No banner, no buttons, and no picture beside the words |
| Markdown, with HTML tables for the cards | Two cards side by side | GitHub draws a border on every table cell, and a README cannot remove it. Four boxes made the page look heavy. |
| Markdown, with images that sit beside the words | No borders. The words stay text. | GitHub decides the text size, the text colour and most gaps |
| Draw every part as an image | Full control of the look | Breaks spec section 5.2, item 4: the words must be text |

Chosen: Markdown, with images that sit beside the words. It is the only option that gives the approved design and keeps the words as text.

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
  logistics-uk.svg             Approved
  pagesuite.svg                Approved
  draughts-game-light.png      Approved, and draughts-game-dark.png
  jwt-validator.png            Approved
```

The repository has no `SECURITY.md` or `CONTRIBUTING.md`. It holds no software to report a fault in or contribute to.

### 2.2 How each part is built

Each method was tested on 2026-12-16, and the cards again on 2026-12-17, with sample text, GitHub's Markdown API and the styles of a live GitHub profile. The tests used Chromium and WebKit (the engine in Safari), at 360 to 1920 pixels wide.

| Part | Method |
| --- | --- |
| Banner | One SVG with no `viewBox`, shown with `width="100%" height="112"`. The text keeps its size at every width. A media query inside the file moves the role line onto two lines when the banner is 540 pixels wide or less. The first line ends after ".NET,", so that both lines fit on the narrowest phone. |
| Link buttons | One SVG for each button and theme, 33 pixels high, inside a link. `<picture>` chooses the light or dark file. All three are on one line of the file, because a line break can put them on separate rows. |
| Headings | Markdown headings: `##` for a section and `###` for a card's name. |
| Cards | The picture comes first, with `align="right"`, so the words go beside it. `<br clear="all">` ends the part beside the picture: after the link on a job card, and after the links on a project card. Everything is Markdown except the picture and the line breaks. |
| Width of a picture | 380 pixels when the window is 1200 pixels wide or more. A `<source media="(min-width: 1200px)">` gives the file a density, such as `3x`, and the browser divides the file's width by it. On a narrower window the same file has no density, so it fills the column and the words go below it. |
| Space below a picture | Each file has an empty, clear strip at the bottom, 14 pixels high at a width of 380. GitHub removes the attributes that could add this space. Without it, the picture touches the card's name on a phone. |
| Space between two cards | An empty line at the end of the first card: `<br><br>` after its last point, or one more `<br>` after its `<br clear="all">`. A `<br>` on its own line between the cards puts the second name 16 pixels lower than its picture. Without the space, on a window of about 900 to 1199 pixels, the second picture is closer to the card before it than to its own name. |
| Dates | Inline code, which GitHub shows as a small grey label. |
| Names that stay on one line | `React&nbsp;Native` and `Merged&nbsp;PRs`. With a normal space, they can split over two lines on a phone. |
| Screenshots and job pictures | `<picture>` inside a link. The Draughts Game screenshot also has sources for its dark version (see below). The rounded corners and the thin outline of a screenshot are part of its file, because GitHub removes styles. |
| Images that are not links | Inside `<picture>`. Otherwise GitHub makes the image a link to its own file. |

The shape of a job card:

```html
<a href="..."><picture><source media="(min-width: 1200px)" srcset="docs/design/images/logistics-uk.svg 3x"><img src="docs/design/images/logistics-uk.svg" align="right" alt="..."></picture></a>

### Logistics UK

...

[My work at Logistics UK](...)<br clear="all">

- ...
```

The `<br clear="all">` is a guard, so keep it. Today the words are a little taller than each picture. If an edit makes them shorter, the break keeps the next part below the picture.

The Draughts Game picture has four sources, in this order:

| Window | Theme rule | File |
| --- | --- | --- |
| Up to 1199 pixels | `(prefers-color-scheme:dark)`, with no space | Dark, no density |
| Up to 1199 pixels | None | Light, no density |
| Any | `(prefers-color-scheme: dark)`, with a space | Dark, density |
| From 1200 pixels | None | Light, density |

The order and the missing space matter. When a visitor fixes GitHub to one theme, GitHub's own script replaces every rule that has the text `prefers-color-scheme: dark`, and the width in that rule is lost. With this order the picture has the right size for every visitor. On a window of up to 1199 pixels, the picture follows the theme of the visitor's system, not a theme fixed in GitHub. Checked on 2026-12-17.

### 2.3 Key decisions

| Decision | Choice | Why | Alternatives rejected |
| --- | --- | --- | --- |
| Card layout | One card below the other, with the picture on the right of the words | No borders, and the points of a job use the full width, so most fit on one line | Two tables side by side: GitHub draws borders. The points of a job beside the picture: the list changes width partway down. |
| Banner | One file that adapts to its own width | Its text never shrinks, so it meets spec section 5.2, item 5. One file to edit. | Two files for wide and narrow screens: the text shrinks or grows between the two sizes |
| Fonts in the SVG files | The viewer's own system fonts, the same list as GitHub | An SVG shown as an image cannot load a font from the web | Put a font in each file: larger files for little gain |
| Image folder | `docs/design/images/` | The approved files are there, and the spec names that path. One copy, so the mockup and the profile cannot differ. | A second folder in the root |
| One file for each picture | The wide and the narrow window use the same file, at a different density | Nothing to keep in step. The clear strip does no harm beside the words. | Two files for each picture: five more files |
| Where the layout changes | At a window of 1200 pixels | The column is then 766 pixels wide, or about 750 with a scrollbar, so the words keep about 350 pixels beside the picture | A smaller window: at 1012 the column is 578 pixels, and the words would have about 180 |
| Automated checks | None in the repository | The page changes rarely and has no code. Goal 4 of the spec rules out a scheduled job. | A CI workflow with a link checker: more to maintain than the page itself |

### 2.4 Design direction

The owner approved the whole page on 2026-12-16, and chose the layout without borders on 2026-12-17. `docs/design/profile.html` shows it. The comment at the top of that file lists each approval.

| Item | Choice |
| --- | --- |
| Signature | The draughts board: the banner's pattern, and small checks in the two job pictures |
| Type | GitHub's own font and sizes. In the banner: the name at 28 pixels, and the role line in a monospace font at 14 pixels, or 13 on two lines. |
| Colour | `#2C2C2A` dark, `#854F0B` brown, `#F1EFE8` cream and `#FAC775` amber. The banner's pattern is the brown at 18% opacity, in squares of 20 pixels. Everything else uses GitHub's colours. |
| Button colours | Light theme: text `#1f2328`, border `#d1d9e0`, background `#ffffff`. Dark theme: text `#f0f6fc`, border `#3d444d`, background `#0d1117`. The solid background keeps a light button readable on a dark page, as spec section 5.2, item 2 asks. |
| Motion | None |
| Content | The exact words in spec section 5.1.1 |

The real page differs from the mockup in these ways, because GitHub controls them:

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
| 4 | At 360, 375, 768, 1280 and 1920 pixels, in both themes, in Chromium and WebKit: no sideways scrolling, no parts on top of each other, pictures beside the words or above them, text size on a phone. Also 1199 and 1200 pixels, where the layout changes, and with GitHub fixed to one theme. At 1280, the browser shows its scrollbar. | Before the merge | 5.2 items 2 and 5 | A layout that breaks on one size |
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
| The profile goes out of date | Medium | The spec keeps counts that change off the page. The owner edits it after a job change or a new project. |
