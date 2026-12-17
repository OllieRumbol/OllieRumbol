# GitHub Profile README — Plan

> **What this document is for:** It answers *how will we build it?* It turns the approved requirements in spec.md into a design, and it is agreed before any code is written.

Status: Approved
Last updated: 2026-12-17

---

## 1. Approach

The profile is one hand-written file, `README.md`, and a folder of images. There is no code to run, no build and no scheduled job, as goal 4 in spec section 3 asks. The words on the banner, the buttons, the whiteboard and the skill pieces are in images, with the same words in their alt text. All other words are normal text. GitHub shows the page as soon as `README.md` is on the `main` branch.

### 1.1 Options considered

GitHub removes inline styles from a README, so the page cannot use the mockup's CSS.

| Option | Pros | Cons |
| --- | --- | --- |
| Plain Markdown only | The simplest file | No banner, no buttons, and no picture beside the words |
| Markdown, with HTML tables for the cards | Two cards side by side | GitHub draws a border on every table cell, and a README cannot remove it. Four boxes made the page look heavy. |
| Markdown, with images that sit beside the words | No borders. The words stay text. | GitHub decides the text size, the text colour and most gaps |
| Draw every part as an image | Full control of the look | Breaks spec section 5.2, item 4: most words must be text |

Chosen: Markdown, with images that sit beside the words. It is the only option that gives the approved design and keeps the words on the cards as text.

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
docs/design/whiteboard.html  The drawing that the two whiteboard pictures are made from
docs/design/images/          Every image, used by the README and by the mockup
  banner.svg                   Already there
  button-portfolio.svg         Already there, and button-portfolio-dark.svg
  button-linkedin.svg          Already there, and button-linkedin-dark.svg
  button-play-draughts.svg     Already there, and button-play-draughts-dark.svg
  draughts-game-light.png      Already there, and draughts-game-dark.png
  jwt-validator.png            Already there
  picktime.svg                 Approved
  whiteboard.png               Approved, and whiteboard-phone.png
  skill-csharp.svg             Approved, and skill-react.svg, skill-typescript.svg,
                               skill-azure.svg, skill-testing.svg, skill-ci.svg
```

`logistics-uk.svg` and `pagesuite.svg` are deleted, because the page has no experience section. The folder then holds 19 files.

The repository has no `SECURITY.md` or `CONTRIBUTING.md`. It holds no software to report a fault in or contribute to.

### 2.2 How each part is built

Each method was tested on 2026-12-16, and the cards, the whiteboard and the skill pieces on 2026-12-17, with sample text, GitHub's Markdown API and the styles of a live GitHub profile. The tests used Chromium and WebKit (the engine in Safari), at 360 to 1920 pixels wide.

| Part | Method |
| --- | --- |
| Banner | One SVG with no `viewBox`, shown with `width="100%" height="112"`. The text keeps its size at every width. A media query inside the file moves the role line onto two lines when the banner is 540 pixels wide or less. The first line ends after ".NET,", so that both lines fit on the narrowest phone. |
| Link buttons | One SVG for each button and theme, 33 pixels high, inside a link. `<picture>` chooses the light or dark file. All three are on one line of the file, because a line break can put them on separate rows. |
| Headings | Markdown headings: `##` for a section and `###` for a card's name. |
| Cards | The picture comes first, with `align="right"`, so the words go beside it. `<br clear="all">` after the links ends the part beside the picture. Everything is Markdown except the picture and the line breaks. |
| Width of a picture | 380 pixels when the window is 1200 pixels wide or more. A `<source media="(min-width: 1200px)">` gives the file a density, such as `3x`, and the browser divides the file's width by it. On a narrower window the same file has no density, so it fills the column and the words go below it. |
| Space below a picture | Each file has an empty, clear strip at the bottom, 14 pixels high at a width of 380. GitHub removes the attributes that could add this space. Without it, the picture touches the card's name on a phone. |
| Space between two cards | An empty line at the end of every card except the last: one more `<br>` after its `<br clear="all">`. A `<br>` on its own line between the cards puts the second name 16 pixels lower than its picture. Without the space, on a window of about 900 to 1199 pixels, the second picture is closer to the card before it than to its own name. |
| Names that stay on one line | `Merged&nbsp;PRs`. With a normal space, it can split over two lines on a phone. |
| Card pictures | `<picture>` inside a link. The Draughts Game screenshot also has sources for its dark version (see below). The rounded corners and the thin outline of a screenshot are part of its file, because GitHub removes styles. `picktime.svg` is 1140 by 546 pixels, so its density is `3x`. |
| Whiteboard | `<picture>` inside a link, with `width="100%"`. A `<source media="(max-width: 543px)">` gives the phone version. On a wider window the column is never less than about 380 pixels, so the words of the wide version are 13 pixels or more. |
| Handwriting on the whiteboard | The words are drawn with Ink Free, a font that comes with Windows, and saved as two PNG files: 1692 by 476 pixels, and 879 by 750 for the phone. That is twice the widest column, and three times the column of a common phone, so they stay sharp. An SVG cannot be used, because an image cannot load a font, and a visitor may not have this one. |
| Skill pieces | Six SVG files, each 134 by 138 pixels, with `width="134"` and inside its own link. GitHub adds about 5 pixels between two rows, and the space between two links adds about 4 beside each piece. All six are on one line of the file, for the same reason as the buttons. |
| Images that are not links | Inside `<picture>`. Otherwise GitHub makes the image a link to its own file. |

The shape of a card:

```html
<a href="..."><picture><source media="(min-width: 1200px)" srcset="docs/design/images/picktime.svg 3x"><img src="docs/design/images/picktime.svg" align="right" alt="..."></picture></a>

### Picktime Automation

...

[Code](...) · [How it was built](...) · [Merged&nbsp;PRs](...)<br clear="all">
```

The `<br clear="all">` is a guard, so keep it. Today the words are a little taller than each picture. If an edit makes them shorter, the break keeps the next part below the picture.

The skill pieces wrap like words, so the number in each row depends on the window:

| Window | Pieces in each row |
| --- | --- |
| 360 to 375 pixels, a phone | 2, 2 and 2 |
| 1012 pixels | 4 and 2 |
| 1200 pixels | 5 and 1 |
| 1279 pixels or more | 6 |

Measured in Chromium and WebKit on 2026-12-17. One piece alone on a row looks less tidy, but it happens only on a window of about 1120 to 1275 pixels. Pieces of 120 pixels would fix it, and would leave a wider gap beside them on a phone and on a wide window.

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
| Card layout | One card below the other, with the picture on the right of the words | No borders, and each card has the full width | Tables side by side: GitHub draws borders |
| Banner | One file that adapts to its own width | Its text never shrinks, so it meets spec section 5.2, item 5. One file to edit. | Two files for wide and narrow screens: the text shrinks or grows between the two sizes |
| Fonts in the SVG files | The viewer's own system fonts, the same list as GitHub | An SVG shown as an image cannot load a font from the web | Put a font in each file: larger files for little gain |
| Whiteboard files | PNG | [Microsoft's font FAQ](https://learn.microsoft.com/en-us/typography/fonts/font-faq) allows graphic files made with the fonts in Windows. Checked on 2026-12-17. The two files are about 103 and 94 KB. | The letters as shapes in an SVG: about 70 KB of text for one version, and the FAQ names only picture files such as PNG. A font from the web: one more licence to follow. |
| Source of the whiteboard | `docs/design/whiteboard.html` holds both versions. To change the words, edit the file on a Windows computer and capture both again with Playwright, which is installed in the `draughtsgame` repository. The comment in the file gives the sizes. | The spec expects the words to change (spec section 5.4, item 6) | Only the PNG files: each change starts from nothing |
| Image folder | `docs/design/images/` | The approved files are there, and the spec names that path. One copy, so the mockup and the profile cannot differ. | A second folder in the root |
| One file for each picture | The wide and the narrow window use the same file, at a different density | Nothing to keep in step. The clear strip does no harm beside the words. | Two files for each picture: more files to keep in step |
| Where the layout changes | At a window of 1200 pixels | The column is then 766 pixels wide, or about 750 with a scrollbar, so the words keep about 350 pixels beside the picture | A smaller window: at 1012 the column is 578 pixels, and the words would have about 180 |
| Automated checks | None in the repository | The page changes rarely and has no code. Goal 4 of the spec rules out a scheduled job. | A CI workflow with a link checker: more to maintain than the page itself |

### 2.4 Design direction

The owner approved the whole page on 2026-12-17. `docs/design/profile.html` shows the page, and the comment at the top of that file lists each approval. It is changed to the new page together with `README.md`. The approved drawings are already in `docs/design/images/`.

| Item | Choice |
| --- | --- |
| Signature | The draughts board: the banner's pattern, the same pattern behind the Picktime picture and the skill pieces, and the pieces themselves |
| Type | GitHub's own font and sizes. In the banner: the name at 28 pixels, and the role line in a monospace font at 14 pixels, or 13 on two lines. |
| Colour | `#2C2C2A` dark, `#854F0B` brown, `#F1EFE8` cream and `#FAC775` amber. The banner's pattern is the brown at 18% opacity, in squares of 20 pixels. The other drawings use the same four colours, the same pattern at 22% opacity, and a few more: `#c9c3b4` and `#c98f3c` for the edges of the pieces, `#c9c3b4` for the frame of the whiteboard, `#1b1b1a` for its ink, `#fff3d6` for a crown on a gold piece, and `#4a4a46` and `#d98e3a` for two rings of the target. The whiteboard is white, so that it looks like a whiteboard in both themes. Everything else uses GitHub's colours. |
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
| An image does not load | The browser shows its alt text, which holds the words of the whiteboard or the skill piece. The words on the cards are text, so they stay. The link still works. |
| The browser does not use the dark version of an image | It shows the light version, which is readable on a dark page too (section 2.4). |
| A mistake reaches the profile | Revert the pull request. The page goes back to the version before it. |

---

## 4. Security

| Item | Decision |
| --- | --- |
| Secrets | None are needed. The staged files are checked before each commit. |
| Personal details | The page shows only what the spec approves. The PNG files hold no metadata. All five were checked on 2026-12-17. A whiteboard file is checked again when it is captured again. |
| SVG files | Drawn by this project, and `whiteboard.html` too. They have no script and load nothing from outside. GitHub also serves them with a policy that blocks scripts. |
| Outside services | None. No badge, counter or stats service, so no other company sees who visits. |
| Dependencies | None, so Dependabot has nothing to update. |

---

## 5. Testing

### 5.1 Principles

The repository has no test code (section 2.3). Each check runs while the page is built, and its result goes in the pull request. The browser checks use Playwright, which is installed in the `draughtsgame` repository. GitHub shows `README.md` on a branch with the same renderer, so most checks run before the page is public on the profile.

### 5.2 Checks

| # | Check | When | Spec | Defect it catches |
| --- | --- | --- | --- | --- |
| 1 | Every approved word, alt text and link in the spec is in `README.md`, exactly. The words drawn in the whiteboard and the skill pieces are also exact, the pieces are in the right order, and the C# piece has the crown. | Before the merge | 5.1.1, 5.2 item 3 | A typing mistake or a lost line |
| 2 | Every link answers with status 200. The owner opens the LinkedIn link. | Before the merge | 8 | A broken link |
| 3 | Every image loads on the branch's own page on github.com | Before the merge | 5.4 item 3 | A wrong path, or an SVG that GitHub refuses |
| 4 | At 360, 375, 768, 1280 and 1920 pixels, in both themes, in Chromium and WebKit: no sideways scrolling, no parts on top of each other, pictures beside the words or above them, the right version of the whiteboard, text size on a phone. Also 543 and 544 pixels, where the whiteboard changes, and 1199 and 1200 pixels, where the cards change, and with GitHub fixed to one theme. At 1280, the browser shows its scrollbar. | Before the merge | 5.2 items 2 and 5 | A layout that breaks on one size |
| 5 | Contrast of the text in the banner, the buttons, the whiteboard and the skill pieces | Before the merge | 5.2 item 2 | Text that is hard to read |
| 6 | The facts are still true in their sources, and the two lines on the whiteboard are still the owner's plans | On the day of the merge | 8 | An old fact |
| 7 | On the real profile, the banner and buttons show without scrolling | After the merge | 5.2 item 1 | A banner that is too tall |
| 8 | The owner looks at the profile in the GitHub mobile app, in the light and dark themes | After the merge | 5.2 items 2 and 5 | A part that the app shows differently |

---

## 6. Infrastructure and deployment

* **Hosting:** GitHub shows the profile. There are no Azure resources.
* **Cost:** none. The repository is public, and the project uses no paid service.
* **Deployment:** merging a pull request that has `README.md` puts the page live. So the pull request with `README.md` is merged only when every check before the merge has passed.
* **The planning documents:** they are merged first. They do not change the profile, because there is no `README.md` yet. The first mockup and images were merged with the first spec. The changes of 2026-12-17 are in the same pull request as `README.md`, so the page and its documents go live together. Nothing else in `docs/` is published.
* **Repository setting:** turn on "Automatically delete head branches". It was off on 2026-12-16. The owner turns it on.
* **Branch protection:** none, because the repository has no CI.

---

## 7. Risks

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| The GitHub mobile app shows the cards, the banner or the dark images differently | Medium. It could not be tested before the page exists. | Check 8 straight after the merge. Fix it, or revert the pull request. |
| GitHub changes how it shows a README, and the layout breaks | Low | The words stay readable, because most of them are text. The owner sees it on the profile and fixes it. |
| The profile goes out of date | Medium. The whiteboard is the most likely part. | The spec keeps counts that change off the page. The owner edits it after a new project, or when a plan on the whiteboard is finished. |
| A file that a skill piece links to moves | Medium. Those projects are still changing. | The owner updates the link. GitHub shows its own "not found" page until then. |
