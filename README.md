# Haven

Haven is an AI-powered care concierge that turns compatible Ring cameras and door sensors into a care coordination hub for older adults, families, and caregivers.

Founded by Kelsey Martinez, a Computer Science student at California State University, Sacramento, and a **Ring $500K Appstore Challenge Finalist**.

## Status

- **Stage:** Working local prototype, in development toward Ring Appstore certification. It is not publicly hosted or Ring-certified yet.
- **Tests:** Seven automated test suites passing (923 checks, December 30, 2026).
- **This repository:** Landing page and privacy policy only. The app code is kept private during development.

## What works today

These run in the local prototype:

- **Ring connection:** account linking and signed Ring webhooks, tested with a real Ring Indoor Cam and door sensor
- **Live view:** watch and listen from a Ring Indoor Cam inside Haven, following the care circle's permissions and rest hours
- **Care circle:** helper invites, trust levels, and availability
- **Tasks and calendar:** one-time and recurring care tasks, reminders, and scheduling
- **Helper visits:** PIN check-in, visit checklists, and check-out notes
- **AI concierge:** plain-language requests, helper suggestions, and draft daily reports the caregiver can edit, approve, or dismiss before the scheduled nightly send
- **Care history:** opt-in history with one-click deletion

## Screenshots

These are real screens from the local prototype, shown with made-up names and example data.

**Overview.** The AI concierge, items waiting for approval, and today's checklist.

![Haven overview with AI concierge, care inbox, and daily checklist](docs/images/overview.png)

**Care circle.** Helpers grouped by trust level, each with their own permissions.

![Haven care circle with three trust levels](docs/images/care-circle.png)

**Calendar.** The week's care tasks and who is covering each one.

![Haven weekly care calendar](docs/images/calendar.png)

**Helper view.** What a helper sees for today and tomorrow.

![Haven helper dashboard for today and tomorrow](docs/images/helper.png)

## Still to come

- Secure hosting for families and Ring reviewers
- Ring Appstore certification and launch
- Two-way talk (Ring currently limits this for third-party apps on Indoor Cams)

## How it's built

Kelsey leads the product design, scope, and testing, and builds Haven with AI-assisted development using **Grok Build** and **Grok Bot**. The prototype uses Node.js, Express, SQLite, a progressive web app front end, the Ring Appstore APIs, and Cloudflare Workers AI.

## Website

- **Live site:** https://kelsey-martinez29.github.io/Haven/
- **Privacy Policy:** https://kelsey-martinez29.github.io/Haven/privacy.html

This repository hosts the static site (`index.html`, `privacy.html`, and `styles.css` at the root) with no build step. A `.nojekyll` file is included so GitHub Pages publishes directly from `main`.

## Important Notice

Haven is a family care coordination and communication tool. It is not a medical device, clinical service, or emergency response system, and should not be used to replace emergency services (911) or professional medical care.

## Contact

For support or privacy requests, open an issue: https://github.com/kelsey-martinez29/Haven/issues
