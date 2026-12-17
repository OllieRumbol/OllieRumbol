<picture><img src="docs/design/images/banner.svg" width="100%" height="112" alt="Hi, I'm Ollie. Full-stack developer · C#, .NET, React, TypeScript and Azure"></picture>

<a href="https://ollierumbol.github.io/portfolio/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/design/images/button-portfolio-dark.svg"><img src="docs/design/images/button-portfolio.svg" width="80" height="33" alt="Portfolio"></picture></a> <a href="https://www.linkedin.com/in/oliver-bourne-a17aa91a3/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/design/images/button-linkedin-dark.svg"><img src="docs/design/images/button-linkedin.svg" width="78" height="33" alt="LinkedIn"></picture></a> <a href="https://ollierumbol.github.io/draughtsgame"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/design/images/button-play-draughts-dark.svg"><img src="docs/design/images/button-play-draughts.svg" width="110" height="33" alt="Play draughts"></picture></a>

These are my own projects, and why I build them. For my work history, see my [portfolio](https://ollierumbol.github.io/portfolio/).

## Projects

<a href="https://ollierumbol.github.io/draughtsgame"><picture><source media="(max-width: 1199px) and (prefers-color-scheme:dark)" srcset="docs/design/images/draughts-game-dark.png"><source media="(max-width: 1199px)" srcset="docs/design/images/draughts-game-light.png"><source media="(prefers-color-scheme: dark)" srcset="docs/design/images/draughts-game-dark.png 2.842x"><source media="(min-width: 1200px)" srcset="docs/design/images/draughts-game-light.png 2.842x"><img src="docs/design/images/draughts-game-light.png" align="right" alt="A draughts game in progress on the live site"></picture></a>

### Draughts Game

A draughts game for the web. Play a friend on one device, or my C# engine at three levels.

*Played by my family's house rules, in memory of my grandad, Ernest Rumbol.*

No ready-made engine plays these rules, so I built one. On Hard, it searches as deep as it can in one second.

React · TypeScript · C# engine on Azure

Alpha-beta search · Unit and end-to-end tests · CI

[Live site](https://ollierumbol.github.io/draughtsgame) · [Engine code](https://github.com/OllieRumbol/DraughtsGameFunction) · [How it was built](https://github.com/OllieRumbol/draughtsgame/blob/main/docs/spec.md) · [Merged&nbsp;PRs](https://github.com/OllieRumbol/draughtsgame/pulls?q=is%3Apr+is%3Amerged)<br clear="all"><br>

<a href="https://ollierumbol.github.io/JWTValidator/"><picture><source media="(min-width: 1200px)" srcset="docs/design/images/jwt-validator.png 3.368x"><img src="docs/design/images/jwt-validator.png" align="right" alt="The home page of the JWT Validator documentation site"></picture></a>

### JWT Validator

A C# library that makes it simple to validate JWTs, such as ID tokens from an OpenID Connect sign-in.

Microsoft's own types for this are powerful, but hard to use correctly.

C# · .NET 10

Over 3,000 NuGet downloads · Tests · CI

[NuGet](https://www.nuget.org/packages/JWTValidator) · [Docs](https://ollierumbol.github.io/JWTValidator/) · [How it was built](https://github.com/OllieRumbol/ID_Token-JWT_Validator/blob/main/docs/spec.md) · [Merged&nbsp;PRs](https://github.com/OllieRumbol/ID_Token-JWT_Validator/pulls?q=is%3Apr+is%3Amerged)<br clear="all"><br>

<a href="https://github.com/OllieRumbol/PicktimeAutomation"><picture><source media="(min-width: 1200px)" srcset="docs/design/images/picktime.svg 3x"><img src="docs/design/images/picktime.svg" align="right" alt="Drawing of an archery target with an arrow in the centre, next to a clock at five past midnight"></picture></a>

### Picktime Automation

Books my archery club's indoor targets minutes after they open, so I never book by hand.

Booking by hand meant being awake at midnight three times a week, from October to March.

C# · .NET 10 · Azure Functions

Timer trigger · Unit tests · CI

[Code](https://github.com/OllieRumbol/PicktimeAutomation) · [How it was built](https://github.com/OllieRumbol/PicktimeAutomation/blob/main/docs/spec.md) · [Merged&nbsp;PRs](https://github.com/OllieRumbol/PicktimeAutomation/pulls?q=is%3Apr+is%3Amerged)<br clear="all">

## What's next

<a href="https://github.com/OllieRumbol/TrackpadWhiteboard"><picture><source media="(max-width: 543px)" srcset="docs/design/images/whiteboard-phone.png"><img src="docs/design/images/whiteboard.png" width="100%" alt="Whiteboard with a handwritten list. Next up: Trackpad Whiteboard, write with one finger. Draughts, let men take kings."></picture></a>

## Skills

Choose a piece to see the code.

<a href="https://github.com/OllieRumbol/DraughtsGameFunction/blob/master/DraughtsGameFunctionService/Engine/GameTreeSearch.cs"><img src="docs/design/images/skill-csharp.svg" width="134" height="138" alt="C#: The draughts engine"></a> <a href="https://github.com/OllieRumbol/draughtsgame/blob/main/src/components/board/Board.tsx"><img src="docs/design/images/skill-react.svg" width="134" height="138" alt="React: The game board"></a> <a href="https://github.com/OllieRumbol/draughtsgame/blob/main/src/game/rules.ts"><img src="docs/design/images/skill-typescript.svg" width="134" height="138" alt="TypeScript: The game rules"></a> <a href="https://github.com/OllieRumbol/PicktimeAutomation/blob/main/PicktimeAutomation/PicktimeAutomation.AzureFunctions/TargetBookingFunction.cs"><img src="docs/design/images/skill-azure.svg" width="134" height="138" alt="Azure: The bookings"></a> <a href="https://github.com/OllieRumbol/draughtsgame/tree/main/e2e"><img src="docs/design/images/skill-testing.svg" width="134" height="138" alt="Testing: In real browsers"></a> <a href="https://github.com/OllieRumbol/draughtsgame/blob/main/.github/workflows/ci.yml"><img src="docs/design/images/skill-ci.svg" width="134" height="138" alt="CI: On every change"></a>

## How I build

I build my own projects with Claude Code, and I decide what it builds, how it builds it, and when the work is done. I approve the specification, plan and tasks before any code is written. On the Draughts Game engine, that meant 35 pull requests and 182 review findings, each one fixed or declined with a reason.

[Read how I work with Claude](https://ollierumbol.github.io/portfolio/claude/) · [See one real pull request](https://github.com/OllieRumbol/DraughtsGameFunction/pull/34)
