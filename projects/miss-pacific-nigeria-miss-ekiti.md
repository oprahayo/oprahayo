# Miss Pacific Nigeria / Miss Ekiti: Paid Voting Platform

A standalone PHP competition platform where supporters buy votes through **Paystack** and organizers run the pageant from a dedicated content management system.

**Developer:** [Afolayan Opeyemi Ayomikun](https://github.com/oprahayo), iWorks Global  
**Public site:** [miss-pacific.com](https://miss-pacific.com/)  
**Stack:** PHP, MySQL, JavaScript, HTML, CSS, Paystack, GitHub and cPanel

## The brief

The organizers needed a pageant website that could work in two modes. During a competition, people needed to find a contestant, buy a chosen number of votes and understand when they had been counted. Between competitions, the website still needed to serve as a public archive for both Miss Pacific Nigeria and Miss Ekiti. I led the engineering work across the public site, organizer CMS, paid-vote workflow, standings and deployment. The result is a standalone application, separate from my earlier WordPress voting plugin.

## How paid voting works

1. **Find a contestant.** Supporters browse or search the directory and select the contestant they want to support.
2. **Choose the vote quantity.** The voting dialog collects the quantity and a contact email. Supporters do not have to create an account. Vote pricing and quantity options are controlled by the competition, rather than entered as a free-form payment amount by the supporter.
3. **Pay through Paystack.** The site sends the supporter to gateway checkout. The payment attempt and the requested votes are separate pieces of information: one says what the supporter paid for; the other says what the competition should count.
4. **Verify before counting.** The server checks payment status before crediting votes. Landing on a success page does not itself count a vote. If a supporter has been debited but the payment is still pending, the vote is not shown as confirmed just because money appears to have left their account.
5. **Reflect verified votes in standings.** The results view reads a standings snapshot. An organizer can keep results unpublished and close public voting independently of the rest of the website.

```mermaid
flowchart LR
    A["Supporter chooses contestant and quantity"] --> B["PHP application records purchase intent"]
    B --> C["Paystack checkout"]
    C --> D{"Payment verified by the server?"}
    D -- "Pending or unsuccessful" --> E["Votes not credited"]
    D -- "Verified" --> F["Record counted votes"]
    F --> G["Standings snapshot"]
    G --> H["Publish results when enabled"]
```

The engineering rule is straightforward: **the browser initiates payment, but it does not decide the vote total.** Checkout, payment verification and public results are separate so a pending payment or closed competition can be represented accurately without displaying misleading numbers.

## Architecture and technology

| Layer | Technologies | Responsibilities |
| --- | --- | --- |
| Public site | Server-rendered PHP, HTML, CSS, JavaScript | Pageant information, contestant directory, voting dialog, results, gallery, history and contact. |
| Application | PHP | Competition state, organizer workflows, payment-provider integration and server-side verification, standings and controlled publication. |
| Data | MySQL | Stores competition, contestant, payment and vote records alongside editorial content. Test data and real results are treated separately. |
| Payment gateway | Paystack | Processes paid vote purchases. The application verifies the payment before treating the requested votes as counted. |
| Results | PHP-rendered views and JavaScript polling | Shows rankings, ties, vote shares, distribution bars, leader gap and changes between standings snapshots. |
| Delivery | GitHub, cPanel, shell, Python 3 and PHP CLI | Versioned deployment packages, checksum checks, preview of file changes, PHP syntax checks and backups before applying updates. Python is used for release tooling, not the web application. |

## Organizer CMS and public experience

- **Competition and contestant management:** the organizer manages competition records, contestant profiles and what should be visible to the public. The directory can stay closed while real contestants are being prepared.
- **Payments and votes:** a dedicated organizer area separates transaction handling from editorial work. The release plan treats payment acceptance and reconciliation as a separate sign-off from the public website.
- **Results dashboard:** a ranked leaderboard and distribution charts answer different questions: who is ahead, by how much, and whether the standings changed. Polling slows during quiet periods, pauses in hidden tabs and indicates stale data rather than presenting it as fresh.
- **Hall of Queens and media:** past winners have year- and title-labelled profiles, persistent links, and a touch-friendly archive carousel. The same site manages the gallery and pageant content.
- **Contact and publishing:** the contact page has a form and an organizer inbox workflow. The sitemap covers public pages without publishing unpublished results. Practice contestant records were archived during launch preparation, without deleting the payment ledger.
- **Mobile layout:** I standardized the menu across templates, kept its position stable during scrolling, and tested the narrow-screen menu on multiple public pages.

## Screenshot: standings during development

![Development screenshot of the Miss Pacific paid-voting scoreboard showing sample totals and vote-share bars](../assets/projects/miss-pacific/standings-development.webp)

*Development capture using practice contestant data. The figures shown are test values, not public election results, live paid votes, or revenue. The final design adds clearer live/test status and more detailed rankings and distribution.*

See the [public homepage and Hall of Queens carousel](https://miss-pacific.com/), the [results page](https://miss-pacific.com/results), and the [public gallery](https://miss-pacific.com/gallery). The public view depends on which competition and results the organizers have published.

## Verification and release

| Check | Evidence from the release |
| --- | --- |
| Public page coverage | Ten public URLs returned HTTP 200 and showed the same seven-link menu. |
| Responsive navigation | Browser checks at 320px and 375px exercised navigation from home to About, Gallery, Hall of Queens and Contestants; desktop checks covered 1024px and 1440px. |
| Standings behaviour | An authenticated test-mode scoreboard refreshed against standings data. This was not a live payment or settlement test. |
| Contact form | Invalid request protection and incomplete submission handling were checked; an isolated storage test and signed-in inbox check passed. Production email delivery was not verified. |
| Deployment | PHP preflight checks passed for the final navigation release, with targeted changes and backups kept separate from payment data. |

### December 2026 production launch

After the initial release, I led a focused engineering and reliability sprint for the live competition:

- Competition-scoped TEST and LIVE environments retain separate order and vote records; switching modes resumes the corresponding existing data. The organizer can pause and resume new voting.
- Server-side schedule enforcement prevents new checkout orders before the opening time. The public countdown automatically refreshes once at opening; the server remains the source of truth.
- Each order is tied to its payment mode. Payment verification checks the gateway reference, amount, currency and status before crediting votes. The credit path is idempotent, so repeated callbacks cannot count the same purchase twice.
- Pending orders are reconciled on a scheduled basis; the administrator can review gateway outcomes, verify an exact reference, and inspect vote-credit discrepancies.
- Composite database indexes and server-side keyset pagination support bounded batches in the transaction view. CSV exports are scoped to the selected contest and mode.
- The mobile voting dialog is centered, compact and dismissible by tapping outside; inputs use a readable size to avoid unintended focus zoom on iOS.

**Validation:** 2,400 isolated synthetic order fixtures exercised the indexed data and pagination paths. Separate gateway classification and schedule-boundary checks were performed. These fixtures are not a concurrent production load test or a claim about maximum capacity. Test-mode checkout and vote credit were verified without real payment.

**Launch observation (23 December 2026):** the public countdown ended, voting buttons became available and the results page displayed LIVE standings with nonzero recorded votes. An independent post-launch reconciliation of the private payment ledger was not available at the time of this check, so the public observation is not a claim about settlement or revenue.

[Public production website](https://miss-pacific.com/) · [Live results](https://miss-pacific.com/results) · [iWorks project showcase](https://iworksgt.com/case-studies/miss-pacific-nigeria-miss-ekiti)

## The main trade-off

I kept the public launch independent from the payment launch. That gave the organizers a website they could review and publish without exposing test standings or accepting real payments before they were ready. It also let me improve the site’s branding, mobile navigation and archive without changing the vote ledger or gateway configuration.

This case study publishes the project design and visual evidence, not the client source, credentials, organizer access, private records or payment data. For source code from my related product, see the separate [Contest Voting System for WordPress](https://github.com/oprahayo/contest-voting-system-wordpress-plugin), which documents Paystack and Flutterwave integrations.
