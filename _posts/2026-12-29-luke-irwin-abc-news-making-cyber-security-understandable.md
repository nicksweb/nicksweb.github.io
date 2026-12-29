---
title: "Luke Irwin on ABC News: making cyber security understandable"
description: "Luke Irwin's ABC News interview explains SIEM, logs and incident recovery in everyday language. Why that understanding matters for businesses and our industry."
date: 2026-12-29 11:00:00 +1000
categories: [Cyber Security]
tags: [cyber-security, small-business, incident-response, media]
toc: false
image:
  path: /assets/images/philipp-katzenberger-cybersecurity-laptop-half-closed.jpg
  alt: "Close-up of a partly closed laptop illuminated in blue, used as an illustrative technology photograph."
---

I thought Luke Irwin did a very good job in his ABC News interview explaining what happens behind the scenes when an organisation is dealing with a cyber incident.

It is a difficult subject to cover on television. There are technical systems, unfamiliar terms and people wanting to know whether their information is safe. Luke gave the general ABC audience a way to understand how an investigation works, without expecting them to arrive with a background in IT.

That deserves some recognition. Those of us working in the industry can become so familiar with the language that we forget how little it means to someone hearing it for the first time.

<iframe class="embed-video youtube" src="https://www.youtube.com/embed/FEd56mzymNY" title="ABC News: Bunnings the latest major company to get hacked — interview with Luke Irwin" width="560" height="315" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

*Interview: ABC News Australia. [Watch the original report on YouTube](https://youtu.be/FEd56mzymNY).*

What stood out to me was his explanation of a **SIEM**, which stands for **Security Information and Event Management**.

That is quite a mouthful. Luke brought it back to something much easier to follow: computers and applications produce records of activity, called logs. Those records can help show which account did something, what happened and when. Bringing them together gives investigators a way to piece together events across different systems.

That is the purpose of a SIEM: collecting and analysing security information so a team can spot suspicious activity and investigate it. [Microsoft's SIEM explainer](https://www.microsoft.com/en-us/security/business/security-101/what-is-siem) provides more detail on that process.

The distinction I would add is that a SIEM can only work with the information made available to it. Logging needs to be configured, records retained and alerts acted on. It supports the people doing the investigation; it does not automatically know everything that happened or restore the business by itself.

But Luke gave viewers the essential starting point. When a company says it is investigating, there is actual evidence to collect and work through.

His explanation of **indicators of compromise** helped with that too. These are clues that may point to an intrusion. Finding one can give a team something to search for elsewhere, gradually revealing more of what happened. The interview's discussion of a house break-in gave viewers a familiar way to think about that search for evidence.

Luke also used the example of someone holding a spare key to explain how a supplier can become a route into another organisation. An everyday comparison like that gives people something to remember when they next hear about a supply chain attack.

The recovery discussion was equally useful. He explained **lateral movement** as an attacker moving between systems, and **dwell time** as the period between getting in and being detected. Those terms help explain why discovering an incident and understanding its full extent are different stages of the work.

His hypothetical backup example made the consequences clear: if a backup contains an existing compromise, restoring it can bring the problem back. Recovery involves understanding the entry point, removing the attacker's access and checking that systems can be restored safely. I also appreciated his acknowledgement of the technical teams trying to untangle complex systems under pressure.

For me, this is why familiarity with these terms matters. Business owners, managers and boards need enough understanding to have useful conversations with the people responsible for their systems. People entering our industry need to learn how to explain them just as clearly.

For a business here in Townsville or elsewhere in North Queensland, that conversation might start with a few straightforward questions:

- What activity are we recording, and how long do we keep those records?
- Who reviews security alerts, and who responds when something looks wrong?
- Have we tested restoring our systems, and how would we check they were safe to use?

The right arrangements will depend on the organisation's size, risks and resources. Understanding what monitoring and recovery are meant to achieve helps a business assess the support it needs.

After [writing about the recent cyber incidents](/posts/nq-cyber-watch-november-december-update/), I think this is a useful follow-up conversation. Alongside the headlines, we need explanations that help people understand the work involved in diagnosis and recovery.

Well done to Luke and the ABC team for making room for that explanation. I would like to see more of our industry taking the time to make these subjects understandable. It gives people a better chance of asking the right questions before they are dealing with an incident themselves.

*Header photograph: [Philipp Katzenberger / Unsplash](https://unsplash.com/photos/closeup-photo-of-turned-on-blue-and-white-laptop-computer-iIJrUoeRoCQ), used for illustration; it does not depict ABC facilities or the interview.*
