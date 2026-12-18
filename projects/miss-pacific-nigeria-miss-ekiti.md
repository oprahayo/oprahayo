# Miss Pacific Nigeria / Miss Ekiti

**Standalone pageant website and competition CMS**  
[Visit the public website](https://miss-pacific.com/) · [Afolayan Opeyemi Ayomikun](https://github.com/oprahayo) · iWorks Global

## What the organizers needed

The organizers needed a site that could do two jobs: tell the story of Miss Pacific Nigeria and Miss Ekiti year-round, and give organizers a way to manage contestants, voting and results around each competition. The public site needed to remain useful even when there was no active vote.

## What I built

I led the full-stack implementation and deployment of the standalone PHP application, building on ideas from my earlier WordPress voting product without making this site depend on WordPress. I worked across the public templates, organizer workflows, data-backed standings, responsive design and release checks.

| Area | How it works |
| --- | --- |
| Public site | Server-rendered pages for the pageant, contestant discovery, standings, gallery, contact and the Hall of Queens. The archive keeps title and year attached to each profile, with permanent links and a mobile-friendly homepage carousel. |
| Organizer CMS | The organizer manages competition records, contestants, website content and media. Practice contestants were archived rather than deleted during launch preparation, leaving the payment ledger untouched. |
| Voting and standings | The voting flow separates the checkout step from vote crediting: votes are intended to count after payment verification. The standings show rank, vote share, distribution and changes between snapshots. A test feed was exercised separately from live paid voting. |
| Contact and discovery | A public contact form routes enquiries to an organizer inbox. The release includes a public sitemap and keeps unpublished results out of it. End-to-end email delivery was not part of the verified release checks. |

**Stack:** PHP, MySQL, JavaScript, HTML and CSS. The project includes integrations for Paystack and Flutterwave; publishing the public site did not turn on live paid voting.

## Engineering decisions

- **Separate editorial publishing from payment readiness.** The site, archive and voting guide can be published while real-money voting stays disabled. This let the organizers review public content without introducing payment transactions.
- **Update the scoreboard without refreshing the page.** The display reads standings snapshots, compares each with the previous one, and polls less often when nothing changes. It pauses when the tab is hidden and indicates when data is stale.
- **Treat mobile navigation as a release check.** I standardized the public menu across pages and kept its toggle on the same side through scrolling and opening. This fixed a visible jump on narrow screens without redesigning desktop navigation.
- **Keep production updates small.** I used versioned release packages with preflight checks and backups. Template and CSS updates could ship independently of the database and payment configuration.

## What was verified

The December 2026 release checks covered ten public URLs, all returning HTTP 200 with the same seven-link menu. Browser checks exercised the mobile menu at 320 and 375 pixels, including navigation from the homepage to About, Gallery, Hall of Queens and Contestants. Desktop navigation was checked at 1024 and 1440 pixels. PHP preflight checks passed for the final navigation update. An authenticated test-mode scoreboard refresh was also observed.

These were browser and release checks, not physical-device testing or live payment acceptance. The public site is deployed; this case study does not claim that public paid voting, production payment acceptance, or the separate queen self-service portal launched.

## Portfolio scope

This is a documentation-only case study. The client application source, deployment configuration, organizer access, payment data and private records are not published here. For a separate, source-available example of my approach to competition tooling, see the [Contest Voting System for WordPress](https://github.com/oprahayo/contest-voting-system-wordpress-plugin).
