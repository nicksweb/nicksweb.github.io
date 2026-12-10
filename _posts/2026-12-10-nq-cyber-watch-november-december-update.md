---
title: "A busy November, a difficult December, and the purpose of NQ Cyber Watch"
description: "A brief NQ Cyber Watch update on recent Australian cyber incidents, the reported numbers, and practical lessons for our regional communities."
keywords: [NQ Cyber Watch, November 2026 cyber incidents, Woolworths cyber incident, Bunnings data breach, regional cyber security]
date: 2026-12-10 12:00:00 +1000
categories: [Cyber Security]
tags: [cyber-security, north-queensland-cyber-watch, data-breach, small-business]
cyber_regions: [townsville, cairns, mackay, charters-towers]
toc: false
image:
  path: /assets/images/philipp-katzenberger-cybersecurity-laptop-half-closed.jpg
  alt: Close-up of a partly closed laptop illuminated by blue light.
---

It's been a little while since I've posted an update here, but I've continued operating the [regional cyber incident tracker]({{ '/cyber-security/incident-tracker/' | relative_url }}). November was a huge month to follow, and December has already brought more difficult news for Australian organisations and the people who rely on them.

We entered November following the **21 October PHP security emergency**. PHP powers many websites, and urgent fixes prompted precautionary shutdowns. Examples included [Cloudways' website and management platform](https://www.cloudways.com/blog/php2shell/) and [Wikimedia's Toolforge and Cloud VPS services](https://phabricator.wikimedia.org/T441908). Those shutdowns were protective responses; being offline did not, by itself, mean a service had been breached.

In November, attention also turned to **NSW Health**. Its Oral Health Fee For Service Scheme administration system suffered unauthorised access on 29 October, affecting records supplied by dental practitioners. NSW Health described an isolated server and said no patient data had been identified as compromised. It is a reminder that the information organisations hold about their workforce and service providers deserves protection alongside customer and patient information. [NSW Health's incident FAQ](https://www.health.nsw.gov.au/oralhealth/Pages/cyber-security-incident-faqs.aspx) explains the confirmed position.

Then came urgent Java updates. [Oracle's November security advisory](https://www.oracle.com/security-alerts/cspunov2026.html) addressed vulnerabilities including CVE-2026-114938, prompting [CISA's call for immediate patching](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/4332a87). The implications reached financial institutions too, with the [Texas Department of Banking issuing an alert](https://www.dob.texas.gov/sites/default/files/files/news/industrynotices/in2026-07.pdf). Software buried inside a business application still needs someone responsible for keeping it secure.

For those of us shopping, working and running businesses locally, these are some of the announcements that stood out:

- **Coles, 16 November:** the company confirmed an investigation but said it had found no evidence of customer, team or supplier data being compromised or removed. Shopping continued normally. [Coles' announcement](https://www.colesgroup.com.au/DownloadFile.axd?file=/Report/ComNews/20261116/03161766.pdf).
- **Woolworths, 4 December:** unauthorised access involved a database holding approximately **14 million Australian member and customer records**. That was the database's size; the number of people affected was still being assessed. [Woolworths' initial announcement](https://announcements.asx.com.au/asxpdf/20261204/pdf/077gx3xp5414tp.pdf).
- **Woolworths, 8 December:** a further incident involving potential unauthorised activity across additional systems led to the precautionary shutdown of online shopping and Everyday Rewards services across Woolworths Australia and New Zealand, BIG W and Milkrun. Stores remained open. [Woolworths' further announcement](https://announcements.asx.com.au/asxpdf/20261208/pdf/077ly3k78h6261.pdf).
- **Australia Post, 8 December:** reporting of the company's disclosure put the exposure at approximately **five million customers**, alongside employment information for **335,000 current and former staff**. [ABC's report](https://www.abc.net.au/news/2026-12-08/australia-post-hack-exposes-data-of-5-million-australians/107477284).
- **Bunnings, 10 December:** parent company Wesfarmers said initial investigations indicated about **70,000 customer and supplier records** had been accessed, including names, email addresses and sometimes phone numbers. Its businesses remained operational. [Wesfarmers' 10 December cyber security update](https://www.wesfarmers.com.au/investor-centre/company-performance-news/asx-announcements?year=2026).

For me, these events underline how much sits behind a familiar shopfront: customer accounts, loyalty programs, supplier portals and staff systems. Shared services can spread disruption across brands. That does not establish that these incidents share an attacker or an entry point, or that every database is connected.

These organisations serve our region, but I haven't treated every national headline as a reason for another NQ Cyber Watch entry. I want this resource to remain useful to the communities I'm connected with. A national retailer having a local store does not tell us how many local people were affected.

My focus remains helping businesses, schools, charities and community organisations take practical steps: know which systems you operate, keep them updated, protect accounts with multi-factor authentication, check access permissions and test that backups can be restored. The [ACSC's small business handbook](https://www.cyber.gov.au/publication/small-business-cyber-security-handbook) is a useful starting point.

I want the tracker and these articles to help people make their next improvement, at a scale they can manage. I've also written a [short introduction to SMB1001]({{ '/posts/smb1001-practical-cyber-security-business-boards/' | relative_url }}) for owners and boards looking for a practical place to start.

*Information checked on 10 December 2026; investigations and reported figures may change. File photograph by [Philipp Katzenberger](https://unsplash.com/@fantasyflip) on [Unsplash](https://unsplash.com/photos/closeup-photo-of-turned-on-blue-and-white-laptop-computer-iIJrUoeRoCQ), used for illustration.*
