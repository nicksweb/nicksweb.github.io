# Editorial checks for the December cyber update and SMB1001 companion

Prepared 10 December 2026, Australia/Brisbane. Publication authorised by the user on 10 December 2026; both articles moved to dated files in `_posts/`. Images reuse existing repository assets and their recorded Unsplash credits. No Unsplash plugin was returned by discovery, and no Unsplash environment variable was found. No new image download or API request was made.

## Corrections applied

- PHP: the emergency response began on 21 October, before November. Cloudways and Wikimedia provide first-party examples of service shutdowns. Do not describe those outages as proof of successful attacks, or broaden Toolforge/Cloud VPS to Wikipedia itself.
- NSW Health: the official FAQ confirms the incident and its date. The claim that the server was forgotten or omitted from audits was not substantiated and is omitted. Attacker claims about document counts are also omitted.
- Java: use Oracle's November advisory and CISA's 17 November bulletin. The Texas Department of Banking notice establishes the relevance to financial institutions without claiming the vulnerability caused the Australian incidents.
- Coles: preserve the qualification in its 16 November announcement; no stolen-record count is established there.
- Woolworths: distinguish the initial database incident from the further incident announced on 8 December. The initial database contained around 14 million records; this was not a verified count of affected individuals. Do not add separate incident figures together.
- Australia Post: the approximately five-million figure belongs here, not to a general Wesfarmers breach. The ABC report also gives 335,000 current/former staff.
- Bunnings: the Wesfarmers statement gives about 70,000 customer and supplier records, not 700,000 customers. The article links to the company's announcement index because direct document access required a temporary query string. The verified document identifier is `1aba880b-05d4-4d64-93f5-d7803bf0fdf1`; title: “Wesfarmers cyber security update”, 10 December 2026. Both same-day updates were retrieved and checked before publication; the second identifier is `f6b44421-61d1-45c6-82f7-a09da786b696`, and the substantive incident information agrees.
- Shared services: the paragraph offers a general operational lesson. It makes no claim about unverified database topology or common attackers.
- Tracker scope: consistent with the existing tracker explanation, these articles do not add national incidents to the incident dataset.
- SMB1001: use DSI's current edition and CyberCert's distinction between attestation and independently audited levels. The board evidence table is the author's suggested oversight approach, not a reproduction of certification controls. Do not promise preparedness based only on company size, legal compliance, insurance eligibility or immunity from incidents.

## Sources

Sources are linked next to the relevant claims in each draft. Prefer the company, vendor and government notices already linked. Bunnings and the Woolworths live service notice were rechecked on 10 December immediately before publication; the article remains consistent with those notices.

## Images

- Update: Philipp Katzenberger, Unsplash photo `iIJrUoeRoCQ`; existing asset `assets/images/philipp-katzenberger-cybersecurity-laptop-half-closed.jpg`.
- SMB1001: algoleague, Unsplash photo `4L3XYF8wt7w`; existing asset `assets/images/algoleague-4L3XYF8wt7w-unsplash-unsplash-cultural-differences-technology-usage.jpg`.

Both assets were visually inspected. The second source URL's descriptive slug says “two women”, but the draft uses the neutral visual description “two people”. No affiliation, breach involvement or certification is implied by either photograph.

## Follow-up enrichment, 10 December 2026

The user requested publication of an enriched incident update using their supplied Guardian excerpts and three regional Woolworths photographs.

- Added attribution to Luca Ittimani, Nick Visser and Josh Taylor and linked the [original Guardian report](https://www.theguardian.com/australia-news/2026/dec/10/tony-burke-warns-of-new-era-of-cyber-attacks-as-woolworths-online-shopping-outage-enters-third-day). The additions summarise the supplied passages about the summer warning, precautionary shutdowns and the differing accounts of Australia Post's notification timeline.
- Used [NAB's own statement](https://www.nab.com.au/news/nab-updates/service-disruption-update) to distinguish its denial-of-service outage from a confirmed data breach.
- Inspected all three supplied photographs. Captions describe visible handwritten signs and stickers without identifying a particular store, photographer or failed internal system. The user's description provides the regional and incident context.
- Renamed the supplied files to `woolworths-back-to-basics-img-5174.jpg`, `woolworths-back-to-basics-img-5175.jpg` and `woolworths-back-to-basics-img-5176.jpg`. Image bytes are unchanged; the existing orientation metadata is preserved. These store photographs have separate supplied-image credits from the Unsplash header image.
- Added lazy loading, intrinsic display dimensions and a responsive layout, with the two portrait photographs side by side on wider screens.

## ABC rolling coverage addition

Added the user's requested [ABC live report](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302) to the published update. The article distinguishes the day of reporting from the dates of the underlying incidents and keeps uncertain exposure separate from confirmed findings. Existing incident totals are not summed. The supplier discussion remains a general lesson, without assigning a shared cause.

Read the [ACSC alert](https://www.cyber.gov.au/alert/critical-vulnerability-in-microsoft-net-framework) and [Microsoft release notes](https://learn.microsoft.com/en-us/dotnet/framework/release-notes/2026/12-08-december-cumulative-update) for the technical paragraph. The ACSC page was retrieved directly after the web reader returned an internal error.

The supplied screenshot was visible in the conversation but had no accessible local image file. Captured the same ABC headline and expanded recap in Chromium instead, without altering its content. The article identifies it as a fresh capture of ABC coverage, credits ABC News and links to the original page. The image is responsive, lazy-loaded and has descriptive alternative text.
