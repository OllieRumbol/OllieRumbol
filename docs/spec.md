# GitHub Profile README — Specification

> **What this document is for:** It answers *what are we building, and why?* It is agreed before any design or code, and it is the source of truth for requirements.

Status: Approved
Last updated: 2026-12-17

---

## 1. Purpose

The owner's GitHub profile page is often the first thing an employer sees after the CV or the portfolio. Today it shows only GitHub's default content. This project adds a profile README that tells an employer, in a few seconds:

1. Who the owner is, and what they build.
2. Why they build it, and where to see it running.
3. Which skills they use, with the code that shows each one.

The profile works with the owner's CV, portfolio and LinkedIn page, and does not repeat them. These three have different jobs:

| Place | Its job |
| --- | --- |
| CV | Work history |
| Portfolio | The whole picture: experience, projects and skills |
| GitHub profile | The projects, and the code behind them |

---

## 2. Background

### 2.1 How a profile README works

Source: [Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme), checked on 2026-11-20.

1. GitHub shows a README on the profile page when the repository has the same name as the account (`OllieRumbol/OllieRumbol`), is public, and has a `README.md` with content in its root.
2. The README is shown above the pinned repositories and the contribution graph. The owner cannot move those two parts.
3. The README is Markdown with limited HTML. JavaScript does not run. Anything that changes must be an image or text that is updated from outside the page.
4. GitHub serves external images through its own image proxy, which can cache them. The proxy does not pass the viewer's light or dark theme to the image server. Source: [GitHub Community discussion 113515](https://github.com/orgs/community/discussions/113515).
5. A README can show a different image for the light and dark themes with the HTML `<picture>` element. Source: [GitHub changelog, 2022-05-19](https://github.blog/changelog/2022-05-19-specify-theme-context-for-images-in-markdown-beta/).
6. The root `README.md` is the profile itself. So it cannot also be the repository's usual front-door document. Every file in the repository is public.
7. GitHub sets the size of the README's text and the width of its column. On a desktop the text is 14 pixels and the column is 846 pixels wide. On a phone the README comes after the photo and bio, almost one full screen down. Measured on a public profile on 2026-12-16.

### 2.2 What employers look for

Research done on 2026-11-20. There is one peer-reviewed study: [Marlow and Dabbish, CSCW 2013](https://www.cs.cmu.edu/~xia/resources/Documents/Marlow-cscw13.pdf), which interviewed 7 employers and 6 job seekers in the US. The other sources are recruiter and hiring-manager articles: [techinterview.org](https://www.techinterview.org/post/3233474626/github-profile-engineers/), [GitHub Docs](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume), [Built In](https://builtin.com/articles/heres-what-5-boston-tech-employers-really-look-your-github-profile) and [Underdog.io](https://underdog.io/blog/what-hiring-managers-look-for-on-github). They are opinion, but they agree. Survey figures often quoted in blogs, such as "83% of hiring managers", could not be traced to a source, and are not used.

1. A reviewer spends about 30 to 90 seconds on a GitHub profile. The README is the first part they read, and sometimes the only part.
2. The pinned repositories and their own READMEs do most of the work. The profile README sends the reader to them.
3. Reviewers look for live demos, and for project READMEs that say what the project is, why it exists and how to try it.
4. They notice a mismatch between the stack a person claims and the languages in their repositories.
5. Recent, steady activity counts. A padded contribution graph is noticed and counts against the person.
6. Tests, real pull requests, design documents and meaningful commits show how a person works. Code accepted into other people's projects is the most trusted signal. Stars and forks are not trusted.
7. Walls of badges, stats cards, visitor counters, long lists of technologies and clutter above the pitch make a profile look generic. The most memorable profiles show something the owner built themselves, not a widget copied from someone else.

### 2.3 What was left out, and why

#### A playable game

An earlier draft of this spec had a draughts game that visitors could play on the profile page. The owner removed it on 2026-12-16, for these reasons:

1. A move on a README needs a GitHub account. Most recruiters have none.
2. A shared game needs a steady flow of players. A profile page cannot count on one, and an idle game looks abandoned.
3. The live draughts site already lets anyone play the same engine, with no account.
4. The space is better used for the projects (section 5.1.1, item 4).

#### A list of recent changes

An earlier draft also had a "Recently shipped" list, made automatically from merged pull requests. The owner removed it on 2026-12-16, for these reasons:

1. The newest change in a repository is often housekeeping, so the titles said little to an employer.
2. GitHub already shows recent activity in the contribution graph below the README, and each project card links to its merged pull requests.
3. Old dates would make the profile look inactive after a busy period at work.
4. It was the only part of the profile that needed code to keep running.

#### An experience section

An earlier draft led with two job cards. The owner removed them on 2026-12-17, for these reasons:

1. The portfolio has a whole page about the same jobs, and work history is the main part of the CV.
2. The projects get little space in those places. GitHub is where the code is, so it is the best place to show them.

The profile links to the portfolio for work history (section 5.1.1, item 3).

---

## 3. Goals and non-goals

### Goals

1. **A clear pitch first.** On a desktop browser, an employer sees the owner's role, stack and links before they scroll.
2. **Projects first.** The projects come before every other section, and nothing on the page repeats the owner's work history.
3. **Claims that can be checked.** Every statement on the profile has a public source: the owner's portfolio, a repository, or the package's page on NuGet. The one exception is why the owner built Picktime Automation, which the owner approved (section 5.1.1, item 4).
4. **Little upkeep.** The profile has no part that changes by itself or needs a scheduled job. The owner edits it when there is something new to show. "What's next" is the part that needs it most: it changes when one of its projects is finished, or the plans change.
5. **No new cost.** The project adds no paid service and no new charge.

### Non-goals

* A game that is played on the profile page, or a list of recent changes (section 2.3).
* The owner's work history (section 2.3).
* Changes to the draughts web app, its engine, or any other project.
* Stats cards, visitor counters or badge walls (section 2.2, item 7). The skill pieces are not badges: this project draws them, and each one opens code that shows the skill (section 5.1.1, item 6).
* Changes to the pinned repositories, their READMEs, or the profile's bio and photo. That is separate work.

---

## 4. External interfaces

### 4.1 GitHub profile README

The profile page at `https://github.com/OllieRumbol` shows `README.md` from the root of the repository `OllieRumbol/OllieRumbol`, within the limits in section 2.1.

---

## 5. Functional specification

### 5.1 Behaviour

#### 5.1.1 Profile content

THE PROFILE SHALL show these parts, in this order:

1. **A banner.** It shows the owner's name, and a line with their role and stack. The background has a draughts-board pattern. The owner decided the following on 2026-11-20:
   * The banner reads exactly "Hi, I'm Ollie", then "Full-stack developer · C#, .NET, React, TypeScript and Azure". Every technology named appears in a featured project (section 2.2, item 4).
   * The banner is static, with no animation.
   * This project draws the banner itself. It does not use a third-party banner or typing service (section 2.2, item 7).
   * The banner does not say that the owner is looking for a job.
   * The banner looks the same in the light and dark themes. The owner decided this on 2026-12-16.
2. **Link buttons.**

   | Button | Links to |
   | --- | --- |
   | Portfolio | <https://ollierumbol.github.io/portfolio/> |
   | LinkedIn | <https://www.linkedin.com/in/oliver-bourne-a17aa91a3/>. Taken from the portfolio spec on 2026-11-20. |
   | Play draughts | <https://ollierumbol.github.io/draughtsgame>. Changed from the game section on 2026-12-16 (section 2.3). |

   There is no CV button. A public CV file would expose personal details. The owner decided this on 2026-11-20.
3. **One line that says what the page is for.** The owner approved these words on 2026-12-17. They are used exactly: "These are the things I build myself, and why. For my work history, see my portfolio." The word "portfolio" links to <https://ollierumbol.github.io/portfolio/>.
4. **Featured project cards.** The heading "Projects". Then three cards, one below the other, in the order below. They have no border. On a wide window the picture is on the right, beside the words. On a phone or a narrow window it is above them. The owner chose this layout on 2026-12-17. Each card has a picture of the project, its name, a one-line description, the problem it solves, its stack, a line of facts, and links. The owner chose the first two projects on 2026-11-20, and the third on 2026-12-17:

   * Draughts Game: `OllieRumbol/draughtsgame`
   * JWT Validator: `OllieRumbol/ID_Token-JWT_Validator` (the library)
   * Picktime Automation: `OllieRumbol/PicktimeAutomation`

   The details of the cards:

   * **Links.** Each card has these links, with this text, in this order.

     | Card | Link text | Links to |
     | --- | --- | --- |
     | Draughts Game | Live site | <https://ollierumbol.github.io/draughtsgame> |
     | Draughts Game | Engine code | <https://github.com/OllieRumbol/DraughtsGameFunction> |
     | Draughts Game | How it was built | <https://github.com/OllieRumbol/draughtsgame/blob/main/docs/spec.md> |
     | Draughts Game | Merged PRs | <https://github.com/OllieRumbol/draughtsgame/pulls?q=is%3Apr+is%3Amerged> |
     | JWT Validator | NuGet | <https://www.nuget.org/packages/JWTValidator> |
     | JWT Validator | Docs | <https://ollierumbol.github.io/JWTValidator/> |
     | JWT Validator | How it was built | <https://github.com/OllieRumbol/ID_Token-JWT_Validator/blob/main/docs/spec.md> |
     | JWT Validator | Merged PRs | <https://github.com/OllieRumbol/ID_Token-JWT_Validator/pulls?q=is%3Apr+is%3Amerged> |
     | Picktime Automation | Code | <https://github.com/OllieRumbol/PicktimeAutomation> |
     | Picktime Automation | How it was built | <https://github.com/OllieRumbol/PicktimeAutomation/blob/main/docs/spec.md> |
     | Picktime Automation | Merged PRs | <https://github.com/OllieRumbol/PicktimeAutomation/pulls?q=is%3Apr+is%3Amerged> |

     The last two on each card show how the owner plans and reviews work (section 2.2, item 6).

   * **Facts, not adjectives.** The line of facts states only what a reviewer can check in the repository, such as automated tests or a deployment pipeline, or on the package's NuGet page. Words such as "robust" or "scalable" are not used. Each fact is checked against its source when the card is written. Checked on 2026-12-16, and Picktime Automation on 2026-12-17:

     | Source | Facts that can be stated |
     | --- | --- |
     | `draughtsgame` | Unit tests (Vitest). End-to-end tests with accessibility checks (Playwright, axe). A CI workflow. Planning documents: spec, plan and tasks. |
     | `DraughtsGameFunction` (the engine) | Alpha-beta search. The Hard level searches as deep as it can in 1,000 ms. |
     | `ID_Token-JWT_Validator` | A test project. A CI workflow. Planning documents: spec, plan and tasks, and one decision record. |
     | The `JWTValidator` page on NuGet | 3,449 downloads in total. |
     | `PicktimeAutomation` | An Azure Function with a timer trigger. Unit tests (MSTest). A CI workflow. Planning documents: spec, plan and tasks. |

   * **Descriptions.** The owner approved the first two on 2026-11-20, and the third on 2026-12-17. The first two are based on the project's own README, and the third on the portfolio's Projects page. The third says "minutes after they open", because the run starts at 00:05 and the bookings open at midnight.

     | Card | Description |
     | --- | --- |
     | Draughts Game | A draughts game for the web. Play a friend on one device, or my C# engine at three levels. |
     | JWT Validator | A C# library that makes it simple to validate JWTs, such as ID tokens from an OpenID Connect sign-in. |
     | Picktime Automation | Books my archery club's indoor targets minutes after they open, so I never book by hand. |

   * **The problem.** Each card says why the project was worth building. The owner approved the first two on 2026-12-16, and the third on 2026-12-17. They are used exactly.

     | Card | Text | Place on the card | Source |
     | --- | --- | --- | --- |
     | Draughts Game | No ready-made engine plays these rules, so I built one. On Hard, it searches as deep as it can in one second. | Under the dedication | The portfolio's Projects page, and the engine's README |
     | JWT Validator | Microsoft's own types for this are powerful, but hard to use correctly. | Under the description | The portfolio's Projects page |
     | Picktime Automation | Booking by hand meant being awake at midnight three times a week, from October to March. | Under the description | The midnight opening, the three runs a week and the season are in the project's spec. The owner approved the rest. |

   * **Facts lines.** The owner approved the first two on 2026-12-16, and the third on 2026-12-17. They replace the lines approved on 2026-11-20. They hold no counts that go out of date. "Over 3,000" stays true, because the total on NuGet only goes up. The total can include automated downloads, so the profile never calls it a number of users.

     | Card | Facts |
     | --- | --- |
     | Draughts Game | Alpha-beta search · Unit and end-to-end tests · CI |
     | JWT Validator | Over 3,000 NuGet downloads · Tests · CI |
     | Picktime Automation | Timer trigger · Unit tests · CI |

   * **Stack lines.** The owner approved the first two on 2026-11-23, and the third on 2026-12-17. Each names only technologies the repository uses.

     | Card | Stack |
     | --- | --- |
     | Draughts Game | React · TypeScript · C# engine on Azure |
     | JWT Validator | C# · .NET 10 |
     | Picktime Automation | C# · .NET 10 · Azure Functions |

   * **The dedication.** The Draughts Game card also has this line, under the description: "Played by my family's house rules, in memory of my grandad, Ernest Rumbol." The owner approved the words on 2026-11-20, and their place on the card on 2026-12-16.
   * **Screenshots.** The Draughts Game and JWT Validator cards have one. Each is captured from the project's live site, and links to that site. All the screenshots have the same shape, 9 wide by 5 high. The owner approves each screenshot before it is published. The owner decided this on 2026-11-20. On 2026-12-16 the owner chose pictures of the whole page, not a close-up, and approved the three files in `docs/design/images/`. On 2026-12-17 the owner chose rounded corners and a thin grey outline for them, so that a white screenshot does not fade into a white page.
     * The Draughts Game screenshot shows a game in progress, in a light and a dark version. The rebuilt site has been live since 2026-11-28.
     * The JWT Validator screenshot shows the documentation site home page, which describes version 2.0.0. The site has no dark theme, so the card uses one version in both themes. Checked on 2026-12-16.
   * **The Picktime Automation picture.** The project has no page to capture, so this project draws its picture, in the banner's colours: an archery target with an arrow, and a clock at 00:05 at night. It holds no words. It links to the repository, and looks the same in the light and dark themes. The owner approved it on 2026-12-17.
5. **What's next.** The heading "What's next", then one picture of a whiteboard with a handwritten list. The owner chose the whiteboard on 2026-12-17, because the first project on it is a whiteboard app. The owner approved these words the same day. They are used exactly:

   * Title: "Next up..."
   * First line: "Trackpad Whiteboard: write with one finger"
   * Second line: "Draughts: let men take kings"

   Each line has an empty tick box. On a wide window the whiteboard also has a small drawing of a touchpad, and of a piece that jumps over a king. A phone gets its own version of the picture, with larger words and no drawings. The picture looks the same in the light and dark themes. It links to the front page of the project, <https://github.com/OllieRumbol/TrackpadWhiteboard>.

   Both lines are real plans. The whiteboard has an approved spec in `OllieRumbol/TrackpadWhiteboard`, and the draughts spec lists the rule option as a later feature. Checked on 2026-12-17.
6. **Skills.** The heading "Skills", the line "Choose a piece to see the code.", then six pictures of a draughts piece, in this order. Each has a symbol, the name and the label. The C# piece has a crown. Each links to code that shows the skill. The owner approved the pieces, the labels and the links on 2026-12-17.

   | Name | Label | Links to |
   | --- | --- | --- |
   | C# | The draughts engine | <https://github.com/OllieRumbol/DraughtsGameFunction/blob/master/DraughtsGameFunctionService/Engine/GameTreeSearch.cs> |
   | React | The game board | <https://github.com/OllieRumbol/draughtsgame/blob/main/src/components/board/Board.tsx> |
   | TypeScript | The game rules | <https://github.com/OllieRumbol/draughtsgame/blob/main/src/game/rules.ts> |
   | Azure | The bookings | <https://github.com/OllieRumbol/PicktimeAutomation/blob/main/PicktimeAutomation/PicktimeAutomation.AzureFunctions/TargetBookingFunction.cs> |
   | Testing | In real browsers | <https://github.com/OllieRumbol/draughtsgame/tree/main/e2e> |
   | CI | On every change | <https://github.com/OllieRumbol/draughtsgame/blob/main/.github/workflows/ci.yml> |

   This project draws the pieces, in the banner's colours. They look the same in the light and dark themes. The full list of the owner's skills stays on the portfolio.
7. **How I build.** A short section that says how the owner works with Claude. The commits in the featured projects already name Claude, so the profile explains who decides what. The owner approved the section and these words on 2026-12-16, and its place as the last section on 2026-12-17. The words are used exactly:

   * Heading: "How I build"
   * Text: "I build my own projects with Claude Code, and I decide what it builds, how it builds it, and when it is done. I approve the specification, plan and tasks before any code. On the Draughts Game engine, that meant 35 pull requests and 182 review findings, each one fixed or declined with a reason."
   * Links, in this order. The owner approved the second on 2026-12-17:
     * "Read how I work with Claude", to <https://ollierumbol.github.io/portfolio/claude/>.
     * "See one real pull request", to <https://github.com/OllieRumbol/DraughtsGameFunction/pull/34>.

   The source of the text is the portfolio's Claude page, checked on 2026-12-16. The two counts are for one finished piece of work, so they do not go out of date.

The pinned repositories and the contribution graph follow, below the README. GitHub places them (section 2.1, item 2).

### 5.2 User interface

1. The banner and the link buttons (section 5.1.1, items 1 and 2) are visible without scrolling on a desktop browser at 1280 × 800.
2. Every part is readable in GitHub's light and dark themes. Text has a contrast of at least 4.5 to 1 against its background, including text inside an image that this project draws. The GitHub mobile apps may always ask for the light version (section 2.1, item 4), so the light version must work everywhere.
3. Every image has alt text:
   * The banner's alt text holds its full text.
   * The Draughts Game screenshot: "A draughts game in progress on the live site".
   * The JWT Validator screenshot: "The home page of the JWT Validator documentation site".
   * The Picktime Automation picture: "Drawing of an archery target with an arrow in the centre, next to a clock at five past midnight".
   * The whiteboard: "Whiteboard with a handwritten list. Next up: Trackpad Whiteboard, write with one finger. Draughts, let men take kings."
   * Each skill piece: its name, a colon and its label, for example "C#: The draughts engine".
   * If a link button is an image, its alt text is the button's text.
4. The opening line, the words on the project cards and the "How I build" section are text, not images, so a screen reader can read them and a search can find them. The words on the whiteboard and the skill pieces are in images, so their alt text holds the same words.
5. On a phone, the page has no sideways scrolling. All text, including the text in the pictures this project draws, is at least 12 pixels in size.

### 5.3 Non-functional requirements

1. **Cost.** The project adds no charge. It uses no paid service.
2. **Security.** The public repository holds no secret, key or password.

### 5.4 Edge cases

1. The repository is renamed or made private. The profile README disappears (section 2.1, item 1).
2. A linked site or repository moves, is renamed or is made private. Its link stops working, so the owner updates the profile.
3. An image does not load. Its alt text is shown, and the card's text and links still work.
4. A viewer uses the GitHub mobile app in the dark theme. They may see the light version of the Draughts Game picture (section 2.1, item 4).
5. A fact on the profile changes, for example the .NET version of a project. Nothing updates by itself, so the owner edits the profile.
6. A project on the whiteboard is finished, or the plans change. The words are part of the picture, so the picture is drawn again, and its alt text changes with it.
7. A file that a skill piece links to moves or is renamed. Its link stops working, so the owner updates it.

---

## 6. Open questions

Each question blocks the section shown. The answers move into that section.

* Q1 Answered on 2026-12-17: the profile has no experience section (section 2.3).
* Q2 Answered on 2026-12-16: the Draughts Game and JWT Validator cards show pictures of the whole page (section 5.1.1, item 4).
* Q3 Answered on 2026-12-16: the dedication to the owner's grandad is on the Draughts Game card (section 5.1.1, item 4).
* Q4 Answered on 2026-12-16: the profile has no list of recent changes (section 2.3).
* Q5 Answered on 2026-12-16: the profile says how the owner works with Claude (section 5.1.1, item 7).
* Q6 Answered on 2026-12-16: each card says what problem the project solves, and has stronger facts (section 5.1.1, item 4).
* Q7 Answered on 2026-12-17: the whiteboard picture links to the front page of the Trackpad Whiteboard project (section 5.1.1, item 5).

---

## 7. Assumptions

1. The owner's GitHub account is `OllieRumbol`. Checked on 2026-11-20.
2. The repository `OllieRumbol/OllieRumbol` exists. It was created on 2026-11-23: public, with an MIT licence and no README, so the profile does not change until a README is added.
3. The portfolio, the draughts site and the JWT Validator documentation site stay at their current addresses. All three answered on 2026-12-16.
4. Visitors to the profile are mostly employers and other developers, on a desktop browser.

---

## 8. Definition of done

* `https://github.com/OllieRumbol` shows the profile README, with the parts in section 5.1.1 in that order.
* The banner and the link buttons are visible without scrolling at 1280 × 800.
* The page meets section 5.2 in the light and dark themes, on a desktop and on a phone.
* Every link on the profile works. The owner checks the LinkedIn link by hand, because LinkedIn blocks automated checks.
* Every fact on the profile is true in its source on the day it is published.
* The project adds no cost, and the repository holds no secret.
