# Cyber awareness tools publication notes

The resource article condenses the author's supplied write-up into a practical introduction, with direct links to the two standalone tools. It is linked from the November–December update. The article image is a screenshot of the demonstration.

## Linking and hosting

Use full-page links. The site's `X-Frame-Options: DENY` and CSP `frame-ancestors 'none'` prevent iframe embedding. An embed would require an explicit, narrowly scoped hosting change; it would also reduce the space available for the activities. Direct links keep the course in its normal browser storage context.

Both HTML files include their own scripts, styles and audio. Removed the demo's external Google Fonts dependency. The root Apache configuration applies a restrictive CSP specifically to these two HTML filenames, allowing `blob:` and `data:` audio while blocking remote resources, connections and form submission. The rest of the site's CSP is unchanged. Keep `webroot-htaccess` deployed: a page-level CSP cannot relax a stricter HTTP policy.

Learner name, organisation settings, module completion and final scores are stored in localStorage. Entries are not uploaded by the course. Server access logs can record visits. Printing and emailing are explicit user actions. No real email was sent during validation.

## Corrections and fixes

- Clarified the mock Microsoft screen and narrowed claims about token lifetime and MFA.
- Changed sample scam domains to `.example` and masked example phone numbers.
- Replaced the induction's contradictory privacy statements with accurate storage and sharing information.
- Allowed 40–45 minutes: listed module estimates total 41 minutes including the final check.
- Cleared an expired completion date when starting an annual refresher, so later reloads preserve new progress.
- Made the supplier map and authenticator card fit narrow mobile screens.

## Validation

Playwright with installed Chromium, using a local HTTP server that applies the production CSP:

- Reproduced blocked audio under the original policy; verified playback with the scoped policy.
- Exercised all five demo scenes, guided transitions, recorded calls, replay, hang-up and display toggles.
- Completed all induction modules, including an unsafe branch and retry.
- Tested failed and passing final checks, printable certificate PDF and the generated email draft link.
- Verified organisation customisation, saved progress, certificate resume, an overdue refresher across reloads, and data erasure.
- Checked every demo scene and induction module for horizontal page overflow at 320px and 390px.
- Observed no JavaScript or CSP errors in the completed run. Requests were limited to the two HTML pages and their in-memory audio blobs; no learner entries were transmitted.
- Production Jekyll build succeeded; built tool HTML matched the source byte for byte.

These checks cover Chromium with desktop and mobile viewport sizes. They do not establish compatibility with every browser or physical phone.

## Sources

- Microsoft, [Storm-2372 conducts device code phishing campaign](https://www.microsoft.com/en-us/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/): device flow abuse and access/refresh tokens; access duration depends on validity.
- Australian Cyber Security Centre, [Learn about scams](https://www.cyber.gov.au/learn-about-scams): verifying requests through trusted contact details, MFA and software updates.

Source pages read on 10 December 2026. The tools and supplied write-up support the descriptions of activities and features.
