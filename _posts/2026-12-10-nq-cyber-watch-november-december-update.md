---
title: "A busy November, a difficult December, and the purpose of NQ Cyber Watch"
description: "An NQ Cyber Watch update on November–December cyber incidents, ABC's 10 December rolling coverage, regional Woolworths disruption and practical lessons."
keywords: [NQ Cyber Watch, November 2026 cyber incidents, Woolworths cyber incident, Bunnings data breach, regional cyber security]
date: 2026-12-10 12:00:00 +1000
last_modified_at: 2026-12-11 19:00:00 +1000
categories: [Cyber Security]
tags: [cyber-security, north-queensland-cyber-watch, data-breach, small-business]
cyber_regions: [townsville, cairns, mackay, charters-towers]
toc: false
image:
  path: /assets/images/philipp-katzenberger-cybersecurity-laptop-half-closed.jpg
  alt: Close-up of a partly closed laptop illuminated by blue light.
---

It's been a little while since I've posted an update here, but I've continued operating the [regional cyber incident tracker]({{ '/cyber-security/incident-tracker/' | relative_url }}). November was a huge month to follow, and December has already brought more difficult news for Australian organisations and the people who rely on them.

**Follow-up, 11 December:** I spoke with WIN News about the Queensland Department of Justice incident. [Watch the report and read my advice on verifying unexpected IT support calls](/posts/win-news-cyber-security-townsville-it-support-scams/). The roundup below remains a snapshot of information available on 10 December.

We entered November following the **21 October PHP security emergency**. PHP powers many websites, and urgent fixes prompted precautionary shutdowns. Examples included [Cloudways' website and management platform](https://www.cloudways.com/blog/php2shell/) and [Wikimedia's Toolforge and Cloud VPS services](https://phabricator.wikimedia.org/T441908). Those shutdowns were protective responses; being offline did not, by itself, mean a service had been breached.

In November, attention also turned to **NSW Health**. Its Oral Health Fee For Service Scheme administration system suffered unauthorised access on 29 October, affecting records supplied by dental practitioners. NSW Health described an isolated server and said no patient data had been identified as compromised. It is a reminder that the information organisations hold about their workforce and service providers deserves protection alongside customer and patient information. [NSW Health's incident FAQ](https://www.health.nsw.gov.au/oralhealth/Pages/cyber-security-incident-faqs.aspx) explains the confirmed position.

Then came urgent Java updates. [Oracle's November security advisory](https://www.oracle.com/security-alerts/cspunov2026.html) addressed vulnerabilities including CVE-2026-114938, prompting [CISA's call for immediate patching](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/4332a87). The implications reached financial institutions too, with the [Texas Department of Banking issuing an alert](https://www.dob.texas.gov/sites/default/files/files/news/industrynotices/in2026-07.pdf). Software buried inside a business application still needs someone responsible for keeping it secure.

For those of us shopping, working and running businesses locally, these are some of the announcements that stood out:

- **Coles, 16 November:** the company confirmed an investigation but said it had found no evidence of customer, team or supplier data being compromised or removed. Shopping continued normally. [Coles' announcement](https://www.colesgroup.com.au/DownloadFile.axd?file=/Report/ComNews/20261116/03161766.pdf).
- **Woolworths, 4 December:** unauthorised access involved a database holding approximately **14 million Australian member and customer records**. That was the database's size; the number of people affected was still being assessed. [Woolworths' initial announcement](https://announcements.asx.com.au/asxpdf/20261204/pdf/077gx3xp5414tp.pdf).
- **Woolworths, 8 December:** a further incident involving potential unauthorised activity across additional systems led to the precautionary shutdown of online shopping and Everyday Rewards services across Woolworths Australia and New Zealand, BIG W and Milkrun. Stores remained open. [Woolworths' further announcement](https://announcements.asx.com.au/asxpdf/20261208/pdf/077ly3k78h6261.pdf).
- **Australia Post, 8 December:** reporting of the company's disclosure put the exposure at approximately **five million customers**, alongside employment information for **335,000 current and former staff**. [ABC's report](https://www.abc.net.au/news/2026-12-08/australia-post-hack-exposes-data-of-5-million-australians/107477284).
- **Bunnings, 10 December:** parent company Wesfarmers said initial investigations indicated about **70,000 customer and supplier records** had been accessed, including names, email addresses and sometimes phone numbers. Its businesses remained operational. [Wesfarmers' 10 December cyber security update](https://www.wesfarmers.com.au/investor-centre/company-performance-news/asx-announcements?year=2026).

The broader picture is still developing. In their [10 December Guardian report](https://www.theguardian.com/australia-news/2026/dec/10/tony-burke-warns-of-new-era-of-cyber-attacks-as-woolworths-online-shopping-outage-enters-third-day), Luca Ittimani, Nick Visser and Josh Taylor described at least 15 companies reporting breaches, following November incidents involving organisations including Flight Centre and Cabcharge. That headline count needs to be read alongside each organisation's own account of what happened.

One distinction matters here: **an unavailable service does not automatically mean stolen information**. The Guardian reported that Chemist Warehouse briefly closed its website for proactive maintenance before restoring it that evening. Separately, [NAB said its 9 December outage was a denial-of-service attack](https://www.nab.com.au/news/nab-updates/service-disruption-update), which overwhelmed its services with traffic. The bank said services had been restored and there was no evidence customer accounts or data had been compromised.

Cybersecurity minister Tony Burke warned in the Guardian report that the pace of attacks would increase over summer. He backed businesses putting **“security over service”** by taking vulnerable systems offline quickly. I think that is an important point for local businesses too. A temporary shutdown can be a responsible decision, even when it makes life difficult for customers. Having a way to explain the interruption and keep essential work moving should be part of the preparation. [Read the Guardian's reporting](https://www.theguardian.com/australia-news/2026/dec/10/tony-burke-warns-of-new-era-of-cyber-attacks-as-woolworths-online-shopping-outage-enters-third-day).

## The ABC's 10 December coverage

By 10 December, the ABC was running [live coverage of the cyber incidents and service disruptions](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302). Seeing so many familiar names together brought home just how much there was to follow. These were **reports and updates gathered on one day**; the attacks themselves did not all happen that day.

Alongside Woolworths, NAB, Australia Post and Bunnings, the ABC covered:

- **4WD Supacentre:** a temporary website shutdown and possible exposure of customer information, including payment details.
- **Estia Health:** unauthorised access, with the extent of the affected information still being assessed.
- **McPherson's:** disrupted online orders following a cyber incident.
- **TFE Hotels:** an incident involving possible exposure of customer data.
- **Albury Wodonga Health:** an ongoing investigation into unauthorised access to patient information.
- **Retail Zoo / Boost Juice:** a loyalty-program supplier incident affecting about **15,000 customers**.
- **Crown Resorts:** a provider breach affecting approximately **10,000 guests**.
- **The Abnormal Beauty Company / DECIEM:** customer information exposed through reviews provider Bazaarvoice in an incident dated **24 November**.

These details come from the [ABC's rolling report](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302), with investigations at different stages. A confirmed incident, possible exposure and a completed assessment of stolen information are different things.

<figure class="my-4">
  <a href="https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302">
    <img src="{{ '/assets/images/abc-cyber-attacks-live-recap-2026-12-10.png' | relative_url }}" alt="ABC News live-blog headline and recap covering Australian cyber incidents, service shutdowns and a Microsoft vulnerability on 10 December 2026." width="1651" height="1280" loading="lazy" class="w-100 normal">
  </a>
  <figcaption class="text-muted small">ABC News' 10 December rolling coverage, captured for this update. Screenshot: ABC News. The recap brings together announcements and developments, rather than establishing a shared attack date or cause. <a href="https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302">Read the original coverage</a>.</figcaption>
</figure>

Closer to home, the ABC's later **Queensland Department of Justice** update attributed the incident to phishing and human error, according to the minister, while the information affected remained under investigation. [ABC's coverage](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302).

The Microsoft warning also deserves a precise description. The [ACSC's 10 December alert](https://www.cyber.gov.au/alert/critical-vulnerability-in-microsoft-net-framework) concerned **CVE-2026-142748**, affecting ASP.NET applications on .NET Framework hosted through **Internet Information Services (IIS)**. It reported active exploitation in Australia and urged affected organisations to patch, restart servers and check for signs of compromise. Microsoft's newer .NET and ASP.NET Core platforms were not affected by this particular flaw. [Microsoft's 8 December update](https://learn.microsoft.com/en-us/dotnet/framework/release-notes/2026/12-08-december-cumulative-update) included the fix. For a business owner, the useful question is whether your provider has checked the systems you depend on and confirmed the required work is complete.

The coverage extended beyond Australia: **Singapore's Changi Airport** reported stolen information relating to **1.7 million passengers**, with flight operations continuing. That was separate from Wesfarmers' Bunnings disclosure. [ABC's report](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302).

For me, the supplier incidents are another reason to ask where our information goes after we collect it. A loyalty program, reviews platform or booking service may hold customer details on a business's behalf. Knowing those relationships matters when someone needs to work out who has been affected and who should contact them.

## What disruption looks like in our region

There was some recovery news too. Woolworths had restored some supply-chain systems and adjusted delivery schedules, but online shopping and home delivery remained unavailable in its evening update. [ABC's Woolworths update](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302). Restoring distribution-centre operations does not necessarily mean customer delivery services are back.

The photographs below show what shoppers are seeing in a regional Woolworths during the disruption: handwritten produce signs and individual price stickers on groceries. There is something very familiar about going back to pen and paper, but it also brings the story down to the shop floor, where staff are keeping things moving and customers are trying to get their shopping done.

<figure class="my-4">
  <img src="{{ '/assets/images/woolworths-back-to-basics-img-5174.jpg' | relative_url }}" alt="Cucumbers and cherry tomatoes displayed with handwritten yellow price signs in a Woolworths produce section." width="4032" height="3024" loading="lazy" class="w-100 normal">
  <figcaption class="text-muted small">Handwritten prices beside the produce display. Regional store photograph supplied for this update.</figcaption>
</figure>

<div class="row g-3 my-4">
  <div class="col-md-6">
    <figure>
      <img src="{{ '/assets/images/woolworths-back-to-basics-img-5175.jpg' | relative_url }}" alt="Packs of small carrots carrying individual handwritten yellow price stickers." width="3024" height="4032" loading="lazy" class="w-100 normal">
      <figcaption class="text-muted small">Individual handwritten stickers on packs of carrots.</figcaption>
    </figure>
  </div>
  <div class="col-md-6">
    <figure>
      <img src="{{ '/assets/images/woolworths-back-to-basics-img-5176.jpg' | relative_url }}" alt="Groceries in a shopping trolley, including prepared meals and dairy snacks with handwritten price stickers." width="3024" height="4032" loading="lazy" class="w-100 normal">
      <figcaption class="text-muted small">The same manual pricing visible on groceries in a shopping trolley.</figcaption>
    </figure>
  </div>
</div>

The photographs show the manual labels; they don't establish which store systems were affected. For me, the practical question is whether an organisation has a workable fallback when its usual tools are unavailable, and whether staff know how to use it.

There is also a communication lesson in the Australia Post response. The [Guardian reported](https://www.theguardian.com/australia-news/2026/dec/10/tony-burke-warns-of-new-era-of-cyber-attacks-as-woolworths-online-shopping-outage-enters-third-day) that Australia Post identified its breach on 4 December and announced it publicly four days later. Anthony Albanese criticised learning about it through news coverage. Communications minister Anika Wells defended the priority given to containing the risk, while chief executive Paul Graham said Australia Post had first worked to establish the impact on individuals. For a business or community organisation, I would take that as a reason to plan communications alongside the technical response: who needs to hear from us, what can we confirm, and when will we update them again?

For me, these events underline how much sits behind a familiar shopfront: customer accounts, loyalty programs, supplier portals and staff systems. Shared services can spread disruption across brands. That does not establish that these incidents share an attacker or an entry point, or that every database is connected.

These organisations serve our region, but I haven't treated every national headline as a reason for another NQ Cyber Watch entry. I want this resource to remain useful to the communities I'm connected with. A national retailer having a local store does not tell us how many local people were affected.

My focus remains helping businesses, schools, charities and community organisations take practical steps: know which systems you operate, keep them updated, protect accounts with multi-factor authentication, check access permissions and test that backups can be restored. The [ACSC's small business handbook](https://www.cyber.gov.au/publication/small-business-cyber-security-handbook) is a useful starting point.

I want the tracker and these articles to help people make their next improvement, at a scale they can manage. I've also written a [short introduction to SMB1001]({{ '/posts/smb1001-practical-cyber-security-business-boards/' | relative_url }}) for owners and boards looking for a practical place to start.

For something to try with your team, I've also put together [two free browser-based cyber awareness tools]({{ '/posts/free-cyber-awareness-tools-regional-queensland-businesses/' | relative_url }}): a phishing demonstration and a Cyber Safety Induction with practical scenarios and a final check.

*Updated on 10 December 2026 with ABC rolling coverage, the ACSC's Microsoft alert, Guardian reporting and regional store photographs. Investigations and reported figures may change. Header photograph by [Philipp Katzenberger](https://unsplash.com/@fantasyflip) on [Unsplash](https://unsplash.com/photos/closeup-photo-of-turned-on-blue-and-white-laptop-computer-iIJrUoeRoCQ), used for illustration. The three Woolworths photographs were supplied for this update; the ABC screenshot is credited above.*
