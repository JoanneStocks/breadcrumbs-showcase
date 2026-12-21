# Breadcrumbs

Breadcrumbs helps people leave behind useful context about where they are, what they are doing, and when they expect to check in.

Most journeys, activities, and tasks end exactly as planned. The challenge arises when somebody misses a planned check-in, becomes stranded, is injured, or simply stops responding.

When that happens, friends, family, colleagues, or search teams often face the same question:

**Where do we start looking?**

Breadcrumbs creates a temporary digital vault containing locations, photographs, notes, voice recordings, plans, and other optional context. The vault remains private unless:
- The user misses a check-in deadline
- The user chooses to release it manually

The result is a practical breadcrumb trail that helps others understand where the user was, what they were doing, and what information was known before contact was lost.

## Live Links

- **About & Walkthrough:** [breadcrumbs.joannestocks.com/about](https://breadcrumbs.joannestocks.com/about)
- **Public Demo Dossier:** [breadcrumbs.joannestocks.com/dossier/demo](https://breadcrumbs.joannestocks.com/dossier/demo)
- **Live App (Private Beta):** [breadcrumbs.joannestocks.com](https://breadcrumbs.joannestocks.com)

> **Note — Invite-Only Preview:** The live app is currently in private beta and limited to pre-registered email addresses while testing continues. You can still explore the [About & Walkthrough](https://breadcrumbs.joannestocks.com/about) and the public [demo dossier](https://breadcrumbs.joannestocks.com/dossier/demo) without signing in.

## Screenshots

| Step 1 — Set Up | Step 2 — Active Session | Step 3 — Dossier Preview |
| :---: | :---: | :---: |
| ![Breadcrumbs Set Up screen with trusted contacts](https://raw.githubusercontent.com/JoanneStocks/breadcrumbs-showcase/main/screenshots/about-setup.png) | ![Active Breadcrumbs session with countdown and quick actions](https://raw.githubusercontent.com/JoanneStocks/breadcrumbs-showcase/main/screenshots/about-session.png) | ![Sample released emergency dossier timeline](https://raw.githubusercontent.com/JoanneStocks/breadcrumbs-showcase/main/screenshots/about-dossier.png) |
| Configure trusted contacts and privacy preferences before heading out. | Start a timed safety session, leave crumbs, or check in safely. | If a timer expires, a curated evidence dossier is released to your contact. |

## Why Breadcrumbs Exists

Many everyday activities involve small amounts of risk but do not justify constant monitoring, live location sharing, or contacting someone beforehand.

Examples include:
- Exploring an unfamiliar city while travelling alone
- Going for a run or walking in remote areas
- Hiking, cycling, fishing, boating, or outdoor fieldwork
- Working alone at weekends or outside normal hours
- Driving long distances
- Climbing ladders or carrying out home maintenance
- Meeting someone for a first date

Breadcrumbs gives people a lightweight way to ensure useful information is available if something goes wrong—without sacrificing privacy or phone battery life when everything goes right.

## How It Works

1. **Create a Session** — Start a session and specify your check-in deadline.
2. **Leave Breadcrumbs** — Optionally record locations, photos, notes, voice recordings, planned routes, vehicle information, meeting details, or activity notes. If you are out of mobile signal, updates are prepared and stored locally on your phone and uploaded automatically to your vault once signal returns.
3. **Check In** — End the session before the deadline when everything goes to plan. Nothing is shared.
4. **Automatic Release** — If you miss your check-in deadline, Breadcrumbs releases the vault to your trusted contacts so they have a clear starting point for where you were, what you were doing, who you planned to meet, and what supporting evidence exists.

## Example Scenarios

- **Solo Traveller:** Exploring an unfamiliar city while travelling alone.
- **Lone Worker:** Working in a laboratory, workshop, office, or field location outside normal hours.
- **First Date:** Recording where you are meeting somebody and key details you would want available if you failed to check in.
- **Remote Evening Trail Run:** Recording a planned route, check-in deadline, and a photograph showing clothing and equipment, even when running through areas with no phone signal.

## AI-Assisted Breadcrumbs

Breadcrumbs uses AI to help users create clear, actionable records quickly:
- Generating clothing and appearance descriptions from selfies
- Producing searchable image descriptions
- Extracting details from vehicle photographs
- Creating structured summaries and concise timelines from session activity

Users can review and edit AI-generated information before it is stored.

## Privacy, Offline & Battery Principles

- **Private by Default:** Information remains private unless the user manually releases the vault or misses a check-in deadline.
- **No Continuous Tracking (Battery-Friendly):** Breadcrumbs is not a live-tracking platform. Locations are captured intentionally through user actions rather than continuous background GPS polling, preserving both privacy and phone battery life.
- **Offline-Ready Vault Sync:** Breadcrumbs works when you lose mobile reception—preparing and queuing breadcrumbs locally on your device so they upload automatically to your vault as soon as connectivity returns.
- **User Control & Minimal Disclosure:** Users control what is stored in their personal vault, and only the context needed to understand the situation is released.
- **Manual Vault Release:** Users may choose to release a vault immediately (for example, when battery life is critically low), capturing a final breadcrumb containing current location, timestamp, device status, and an optional photograph or voice note.

## What Breadcrumbs Is Not

Breadcrumbs is a personal precaution tool, not:
- An emergency services replacement
- A family or employer surveillance tool
- A continuous live-monitoring platform

## Technology

- Progressive Web App (PWA)
- React & TypeScript
- Offline-first local queuing & user-controlled Google Drive vault storage
- AI-assisted context generation

## Development

**Requirements:** Node.js, pnpm

```bash
pnpm install
pnpm dev
pnpm build
```

## Status

Breadcrumbs is an active project exploring how privacy-first digital check-ins, offline-resilient evidence collection, and AI-assisted context capture can improve outcomes when somebody misses a check-in.

Rather than continuously monitoring people, Breadcrumbs focuses on a simple question:

*If somebody misses a check-in, what information would help others understand where they were, what they were doing, and where to start looking?*
