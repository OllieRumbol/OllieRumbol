# GitHub Profile README — Specification

> **What this document is for:** It answers *what are we building, and why?* It is agreed before any design or code, and it is the source of truth for requirements.

Status: Approved
Last updated: 2026-12-17

---

## 1. Purpose

The owner's GitHub profile page is often the first thing an employer sees after the CV or the portfolio. Today it shows only GitHub's default content. This project adds a profile README that tells an employer, in a few seconds:

1. Who the owner is, and what they build.
2. What they have led and changed at work.
3. Where to see their work running, and how it was built.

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
4. The space is better used for the owner's experience (section 5.1.1, item 3).

#### A list of recent changes

An earlier draft also had a "Recently shipped" list, made automatically from merged pull requests. The owner removed it on 2026-12-16, for these reasons:

1. The newest change in a repository is often housekeeping, so the titles said little to an employer.
2. GitHub already shows recent activity in the contribution graph below the README, and each project card links to its merged pull requests.
3. Old dates would make the profile look inactive after a busy period at work.
4. It was the only part of the profile that needed code to keep running.

---

## 3. Goals and non-goals

### Goals

1. **A clear pitch first.** On a desktop browser, an employer sees the owner's role, stack and links before they scroll.
2. **Experience before projects.** An employer reads what the owner has led and changed before they reach the project cards.
3. **Claims that can be checked.** Every statement on the profile has a public source: the owner's portfolio, a repository, or the package's page on NuGet. The one exception is the size of the teams the owner led, which the owner supplied (section 5.1.1, item 3).
4. **Little upkeep.** The profile has no part that changes by itself or needs a scheduled job. The owner edits it when there is something new to show.
5. **No new cost.** The project adds no paid service and no new charge.

### Non-goals

* A game that is played on the profile page, or a list of recent changes (section 2.3).
* Changes to the draughts web app, its engine, or any other project.
* Stats cards, visitor counters or badge walls (section 2.2, item 7).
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
3. **Experience.** A short section that shows what the owner has led and changed at work. The owner decided on 2026-12-16 that it comes before the projects.

   The section has two job cards, the current job first, one below the other. A card has no border. On a wide window the picture is on the right, beside the first words, and the three points are under it at full width. On a phone or a narrow window the picture is above the words. The owner chose this layout on 2026-12-17, in place of two cards with borders, side by side. The owner approved the words below on 2026-12-16. The words are used exactly. They replace longer points that were approved earlier the same day.

   Heading: "Experience". Each card has these parts, in this order:

   | Part | Logistics UK card | PageSuite card |
   | --- | --- | --- |
   | Picture | `docs/design/images/logistics-uk.svg` | `docs/design/images/pagesuite.svg` |
   | Company | Logistics UK | PageSuite |
   | Job title | Full Stack Developer | Junior Developer to Backend Team Lead |
   | What the work is | Vision, its platform for driver and fleet compliance | Digital publishing for publishers around the world |
   | Dates, in a small label | March 2023 – now | June 2020 – March 2023 |
   | Technologies | C# · Azure · SQL Server · React · React Native | C# · .NET · AWS · TypeScript |
   | Link text | My work at Logistics UK | My work at PageSuite |
   | Links to | <https://ollierumbol.github.io/portfolio/experience/#logistics> | <https://ollierumbol.github.io/portfolio/experience/#pagesuite> |
   | Three points | See the first table below | See the second table below |

   **Logistics UK**

   | Bold lead | Text | Source on the portfolio's Experience page, checked on 2026-12-16 |
   | --- | --- | --- |
   | Delivered two new products to hard deadlines. | Driver licence and grey fleet checks, both on time in 2025. | Logistics UK, 2025: Licence check, and Grey fleet check |
   | Helped the same team take on more work. | AI now reads the first email about each Penalty Charge Notice. | Logistics UK, 2026: PCN microservice |
   | Raised the standard. | I introduced Dapper, now used in almost every microservice. I also mentor new starters, and I have been scrum master. | Logistics UK: Beyond the code |

   **PageSuite**

   | Bold lead | Text | Source on the portfolio's Experience page, checked on 2026-12-16 |
   | --- | --- | --- |
   | Went from junior developer to leading three teams. | Team lead in under two years, then about 10 people, including a technical lead. | PageSuite: the role dates, and Backend Team Lead. The number of people and the technical lead come from the owner, 2026-12-16. |
   | Set the technical direction. | I made the case for modern .NET, and new work used it. | PageSuite: Backend Technical Lead |
   | Cut sign-in set-up from days to hours. | I built a single sign-on gateway for every product. | PageSuite: Backend Technical Lead |

   * This project draws the two pictures, in the banner's colours. They show the kind of work, and hold no words and no company logo. Each picture has the same link as its card. They look the same in the light and dark themes.
   * The technologies are chosen from the ones the portfolio lists for that job.
   * The section says nothing about an employer that the portfolio does not already publish, except the size of the teams the owner led.
   * It states no measured result that the owner has not supplied.
4. **Featured project cards.** The heading "Projects", so that the project cards and the job cards do not run together. Then two cards, the Draughts Game first, one below the other. They have no border. On a wide window the screenshot is on the right, beside the words. On a phone or a narrow window it is above them. The owner chose this layout on 2026-12-17. Each card has a screenshot of the project, its name, a one-line description, the problem it solves, its stack, a line of facts, and links. The owner chose these projects on 2026-11-20:

   * Draughts Game: `OllieRumbol/draughtsgame`
   * JWT Validator: `OllieRumbol/ID_Token-JWT_Validator` (the library)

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

     The last two on each card show how the owner plans and reviews work (section 2.2, item 6).

   * **Facts, not adjectives.** The line of facts states only what a reviewer can check in the repository, such as automated tests or a deployment pipeline, or on the package's NuGet page. Words such as "robust" or "scalable" are not used. Each fact is checked against its source when the card is written. Checked on 2026-12-16:

     | Source | Facts that can be stated |
     | --- | --- |
     | `draughtsgame` | Unit tests (Vitest). End-to-end tests with accessibility checks (Playwright, axe). A CI workflow. Planning documents: spec, plan and tasks. |
     | `DraughtsGameFunction` (the engine) | Alpha-beta search. The Hard level searches as deep as it can in 1,000 ms. |
     | `ID_Token-JWT_Validator` | A test project. A CI workflow. Planning documents: spec, plan and tasks, and one decision record. |
     | The `JWTValidator` page on NuGet | 3,449 downloads in total. |

   * **Descriptions.** The owner approved these on 2026-11-20. Each is based on the project's own README.

     | Card | Description |
     | --- | --- |
     | Draughts Game | A draughts game for the web. Play a friend on one device, or my C# engine at three levels. |
     | JWT Validator | A C# library that makes it simple to validate JWTs, such as ID tokens from an OpenID Connect sign-in. |

   * **The problem.** Each card says why the project was worth building. The owner approved these words on 2026-12-16. They are used exactly.

     | Card | Text | Place on the card | Source, checked on 2026-12-16 |
     | --- | --- | --- | --- |
     | Draughts Game | No ready-made engine plays these rules, so I built one. On Hard, it searches as deep as it can in one second. | Under the dedication | The portfolio's Projects page, and the engine's README |
     | JWT Validator | Microsoft's own types for this are powerful, but hard to use correctly. | Under the description | The portfolio's Projects page |

   * **Facts lines.** The owner approved these on 2026-12-16. They replace the lines approved on 2026-11-20. They hold no counts that go out of date. "Over 3,000" stays true, because the total on NuGet only goes up. The total can include automated downloads, so the profile never calls it a number of users.

     | Card | Facts |
     | --- | --- |
     | Draughts Game | Alpha-beta search · Unit and end-to-end tests · CI |
     | JWT Validator | Over 3,000 NuGet downloads · Tests · CI |

   * **Stack lines.** The owner approved these on 2026-11-23. Each names only technologies the repository uses.

     | Card | Stack |
     | --- | --- |
     | Draughts Game | React · TypeScript · C# engine on Azure |
     | JWT Validator | C# · .NET 10 |

   * **The dedication.** The Draughts Game card also has this line, under the description: "Played by my family's house rules, in memory of my grandad, Ernest Rumbol." The owner approved the words on 2026-11-20, and their place on the card on 2026-12-16.
   * **Screenshots.** Each screenshot is captured from the project's live site, and links to that site. All the screenshots have the same shape, 9 wide by 5 high. The owner approves each screenshot before it is published. The owner decided this on 2026-11-20. On 2026-12-16 the owner chose pictures of the whole page, not a close-up, and approved the three files in `docs/design/images/`. On 2026-12-17 the owner chose rounded corners and a thin grey outline for them, so that a white screenshot does not fade into a white page.
     * The Draughts Game screenshot shows a game in progress, in a light and a dark version. The rebuilt site has been live since 2026-11-28.
     * The JWT Validator screenshot shows the documentation site home page, which describes version 2.0.0. The site has no dark theme, so the card uses one version in both themes. Checked on 2026-12-16.
5. **How I build.** A short section that says how the owner works with Claude. The commits in the featured projects already name Claude, so the profile explains who decides what. The owner approved the section, its place after the cards, and these words on 2026-12-16. They are used exactly:

   * Heading: "How I build"
   * Text: "I build my own projects with Claude Code, and I decide what it builds, how it builds it, and when it is done. I approve the specification, plan and tasks before any code. On the Draughts Game engine, that meant 35 pull requests and 182 review findings, each one fixed or declined with a reason."
   * Link: "Read how I work with Claude", to <https://ollierumbol.github.io/portfolio/claude/>.

   The source is the portfolio's Claude page, checked on 2026-12-16. The two counts are for one finished piece of work, so they do not go out of date.

The pinned repositories and the contribution graph follow, below the README. GitHub places them (section 2.1, item 2).

### 5.2 User interface

1. The banner and the link buttons (section 5.1.1, items 1 and 2) are visible without scrolling on a desktop browser at 1280 × 800.
2. Every part is readable in GitHub's light and dark themes. Text has a contrast of at least 4.5 to 1 against its background, including text inside an image that this project draws. The GitHub mobile apps may always ask for the light version (section 2.1, item 4), so the light version must work everywhere.
3. Every image has alt text:
   * The banner's alt text holds its full text.
   * The Logistics UK picture: "Drawing of a driver licence with a tick, next to a lorry".
   * The PageSuite picture: "Drawing of newspapers, a sign-in screen and a stack of draughts pieces with a crown".
   * The Draughts Game screenshot: "A draughts game in progress on the live site".
   * The JWT Validator screenshot: "The home page of the JWT Validator documentation site".
   * If a link button is an image, its alt text is the button's text.
4. The words on the job cards and the project cards, and the "How I build" section, are text, not images, so a screen reader can read them and a search can find them.
5. On a phone, the page has no sideways scrolling. All text, including the text in the banner, is at least 12 pixels in size. The one exception is the small label for the dates on a job card: GitHub shows it at 11.9 pixels.

### 5.3 Non-functional requirements

1. **Cost.** The project adds no charge. It uses no paid service.
2. **Security.** The public repository holds no secret, key or password.

### 5.4 Edge cases

1. The repository is renamed or made private. The profile README disappears (section 2.1, item 1).
2. A linked site or repository moves, is renamed or is made private. Its link stops working, so the owner updates the profile.
3. An image does not load. Its alt text is shown, and the card's text and links still work.
4. A viewer uses the GitHub mobile app in the dark theme. They may see the light version of the Draughts Game picture (section 2.1, item 4).
5. A fact on the profile changes, for example the owner's job or the .NET version of a project. Nothing updates by itself, so the owner edits the profile.

---

## 6. Open questions

Each question blocks the section shown. The answers move into that section.

* Q1 Answered on 2026-12-16: the owner approved the words of the experience section, and its design as two job cards (section 5.1.1, item 3). On 2026-12-17 the owner chose cards without borders.
* Q2 Answered on 2026-12-16: the cards show pictures of the whole page (section 5.1.1, item 4).
* Q3 Answered on 2026-12-16: the dedication to the owner's grandad is on the Draughts Game card (section 5.1.1, item 4).
* Q4 Answered on 2026-12-16: the profile has no list of recent changes (section 2.3).
* Q5 Answered on 2026-12-16: the profile says how the owner works with Claude (section 5.1.1, item 5).
* Q6 Answered on 2026-12-16: each card says what problem the project solves, and has stronger facts (section 5.1.1, item 4).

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
