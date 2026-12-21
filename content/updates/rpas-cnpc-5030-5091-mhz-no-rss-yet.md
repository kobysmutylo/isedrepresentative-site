---
title: RPAS Decision: No RSS Yet for 5030-5091 MHz Drone Links
description: ISED's RPAS framework decision, announced December 12, 2026, makes aircraft stations licence-exempt at 10 watts and declines to write an RSS for the band yet.
h1: ISED's RPAS decision: how a drone control link gets approved in Canada when there is no RSS
short: RPAS decision
type: update
date: 2026-12-21
updated: 2026-12-21
---

<div class="answer" markdown="1">
ISED published its <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/learn-more/key-documents/consultations/decision-policy-licensing-and-technical-framework-remotely-piloted-aircraft-systems-rpas-certain" rel="noopener">Decision on a Policy, Licensing and Technical Framework for Remotely Piloted Aircraft Systems</a> in November 2026 and announced it by Gazette Notice SMSE-016-26, dated December 3, 2026, in the Canada Gazette, Part I, on December 12, 2026. The 5030-5091 MHz band is now designated for RPAS command and non-payload communications. An aircraft station talking to a ground station is licence-exempt, capped at 10 watts of output power. ISED also decided not to write a Radio Standards Specification for the band, and called that premature until a band plan exists. If you build the radio that sits in that link, there is currently no RSS to certify it against, and <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-standards-procedures-rsp/rsp-100-certification-radio-apparatus-and-broadcasting-equipment" rel="noopener">RSP-100</a> reaches equipment that falls under an RSS. The cellular module in the same airframe is a different question, and it has not changed.
</div>

## What ISED decided about the control link

Decision D1 designates 5030-5091 MHz for RPAS command and non-payload communications, which the industry calls CNPC, and removes footnote 5.444 from the Canadian Table of Frequency Allocations. D2 lists what the link may carry: control signals, air traffic control relay, detect-and-avoid radar data, safety-of-flight weather and video, and onboard system monitoring. Payload video to a customer is not on that list.

Ground stations, which ISED calls aeronautical stations, go through the existing radio licensing process under D4, and under D9 their licensees carry the duty to resolve harmful interference. Aircraft stations communicating with those ground stations are licence-exempt under D7. Satellite links take 20-year space station licences or foreign satellite approvals with no expiry under D5, and aircraft earth stations get an annual generic earth station licence expiring every March 31, with high expected renewal, under D10 through D12. Licence-exempt detect-and-avoid radar is permitted in 15.4-15.7 GHz under D8.

Two things you will want are not in the document. D3 says there is no band plan yet. D13 defers the dynamic frequency management system, which would have assigned frequencies in real time through third-party administrators, to a future technical consultation. In the meantime D14 and D15 allow case-by-case temporary licences in a 10 MHz slice, 5065-5075 MHz, which ISED may modify later.

## Why "no RSS" is the headline for an equipment maker

Decision D17 is the one to read twice. ISED declined to develop a Radio Standards Specification for RPAS equipment in this band now, and paragraph 147 explains why: it is premature before a band plan is set, and any RSS would follow stakeholder consultation.

Section 1 of RSP-100, Issue 12, limits its scope to Category I equipment subject to an RSS or to broadcasting equipment technical standards. The <a href="https://ised-isde.canada.ca/site/certification-engineering-bureau/en/wireless-equipment-standards-knowledge-center/radio-standards-specifications" rel="noopener">published RSS list</a> has no entry covering 5030-5091 MHz. RSS-111 covers 4940-4990 MHz for public safety and RSS-248 covers 5925-7125 MHz, and the CNPC band sits in the gap between them.

So the usual route does not actually reach your radio. No RSS means nothing for a test lab to measure against, nothing for a certification body to file, and no IC number at the end of it. That is not a gap you can close by picking a different certification body. It is what the decision says, and section 8 confirms that existing RSSs continue to apply until ISED consults on changes.

I would treat this as a timing question rather than a permanent exemption for your product. ISED said an RSS may come once a band plan exists, and a band plan is already queued behind a future consultation. If you are planning a 2028 launch into Canada, assume a standard arrives somewhere in that window.

## Where the 10 watts actually lives

The technical requirement did not disappear. It moved to a document your certification people have probably never opened.

D16 requires RPAS equipment in 5030-5091 MHz to meet the minimum operational performance standards in RTCA DO-362A. For ground stations that obligation goes into conditions of licence. For licence-exempt aircraft stations it goes into <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/official-publications/information/regulations-reference-rbr/rbr-1-technical-requirements-operation-mobile-stations-aeronautical-service" rel="noopener">RBR-1</a>, Technical Requirements for the Operation of Mobile Stations in the Aeronautical Service, which is part of ISED's Regulations by Reference series rather than its equipment standards series. The decision adds a new item 31 to Schedule II of RBR-1 listing 5030-5091 MHz for RPAS CNPC as primary and licence-exempt, with output power capped at 10 watts. Paragraph 78 says antenna gain falls outside RBR-1's scope, so the document gives no gain figure to design to. Schedule III loses the microwave landing system reference at 5030-5091 MHz in item 14, and gains detect-and-avoid radar at 15.4-15.7 GHz in a new item 20.

Read DO-362A before you treat it as a substitute for an RSS. The base document, RTCA DO-362, is the Command and Control (C2) Data Link Minimum Operational Performance Standards (Terrestrial), issued December 17, 2020, and it runs to roughly 676 pages. Its own scope puts certification testing outside the standard. It tells you how the link has to perform. It does not tell your test lab what to measure or your certification body what to accept.

That is the practical shape of compliance in this band right now: a performance standard written for aviation, a power limit in an aeronautical regulations document, and nothing in between that produces a certificate.

## The cellular radio in the same airframe is a different question

Section 6 of the decision handles the other half of a modern drone, the modem that talks to a commercial network. D23 permits RPAS aerial user equipment in five bands: 600 MHz, 700 MHz, AWS-1, AWS-3 and PCS. Those bands already have standards. RSS-130 covers 600 and 700 MHz, RSS-139 covers 1710-1780 and 2110-2200 MHz, and RSS-133 covers 2 GHz PCS. A module certified under those standards stays certified, and D28 leaves the licence conditions for the five bands unchanged.

Three lines in section 6 matter to your product roadmap.

D24 holds back 800 MHz cellular, 2500 MHz, 3500 MHz, 3800 MHz, AWS-4, the 700 MHz public safety band at 758-768 and 788-798 MHz, and the non-competitive local licensing, wireless communication service and access licensing spectrum, and each waits on a targeted consultation. If your module's selling point is a band on that list, aerial use in Canada is not authorised yet.

D21 prohibits aerial base stations, tethered or untethered, and dedicated RPAS terrestrial base stations. A flying cell site is outside this framework, not inside it with conditions.

D35 is the one I would flag to your engineering team. ISED may add RSS requirements for aerial user equipment later, and it names power limits and transmit power control as the examples, after it consults. A handset-class module you have certified today could face extra rules for airborne use. D39 says out-of-band emission limits protecting meteorological satellite services will be considered in future RSS revisions, which points the same way.

Transport Canada sits alongside all of this and does not care how ISED classifies the radio. Section 7 of the decision requires operators to use equipment meeting Transport Canada requirements before flying, under CAR 901 Divisions VI and XI and Standard 922, with advisory circulars 901-001, 922-001 and 901-002. Your Canadian customer can hold a perfectly valid ISED authorisation and still be unable to fly the aircraft.

## What this does to a Canadian Representative appointment

Section 4.1 of RSP-100 requires a Canadian representative where the applicant's company address is not within Canada. The requirement attaches to a certification application, and the appointment has to stay valid for as long as the product is offered on the Canadian market. Our guide on [the RSP-100 requirement](/guides/canadian-representative-requirement-rsp-100/) sets out what the letter has to contain.

No certification means nothing for the appointment to attach to. A pure CNPC radio built only for 5030-5091 MHz has no IC number today, so nobody has to appoint a representative for it today either. That is an honest answer, and I would not plan around it for long.

Almost nothing shipping into Canada is only that radio. The aircraft carries a cellular module certified under RSS-130, RSS-133 or RSS-139, very likely a Wi-Fi radio under RSS-247, and often a short-range link under RSS-210. Someone holds each of those certificates. A foreign applicant needs a representative for each IC number, as our guide on [one representative letter per IC ID](/guides/one-representative-letter-per-ic-id/) explains. The CNPC link is the one part of the airframe that currently escapes the requirement, and it is the part your customer's lawyer will ask about last.

There is one more trap worth naming, because this decision will encourage exactly the wrong inference. Licence-exempt does not mean uncertified in Canada. RSS-210 equipment is licence-exempt and Category I, and certification is required before it may be marketed. Only Category II equipment escapes certification, and we covered where that line now falls in [RSS-310 Issue 6](/updates/rss-310-issue-6-category-ii-receivers/). The CNPC band is outside the certification regime because no standard applies to it, not because the aircraft station is licence-exempt.

## What to do

- **Split your bill of materials by band before anyone quotes you a compliance budget.** The CNPC radio, the cellular module and the payload radios sit in three different regimes, and only one of them currently has no filing path.
- **Read DO-362A if you are building the link.** The RSS list will not help you here. DO-362A is a performance standard for the C2 link, and ISED has made it the substantive requirement through conditions of licence and RBR-1.
- **Design to 10 watts output and ask your certification body about antenna gain.** Paragraph 78 puts gain outside RBR-1's scope, which leaves the question open rather than answered.
- **Watch for the band plan consultation.** An RSS for this band becomes likely once a plan exists, and D17 ties the two together.
- **Tell your Canadian distributor about D21 and D24 now.** Aerial base stations are prohibited, and several band groups are still waiting on targeted consultations.
- **Keep every existing representative appointment current.** The cellular, Wi-Fi and short-range certifications in the same aircraft are unaffected by this decision, and the [Canadian Representative service](/canadian-representative-service/) covers each IC number on a ten-year term.

<div class="source" markdown="1">
**Sources.** ISED, <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/learn-more/key-documents/consultations/decision-policy-licensing-and-technical-framework-remotely-piloted-aircraft-systems-rpas-certain" rel="noopener">Decision on a Policy, Licensing and Technical Framework for Remotely Piloted Aircraft Systems (RPAS) in Certain Frequency Bands</a> (November 2026), decisions D1-D19 and D20-D40, and paragraphs 78 and 147. ISED, Gazette Notice SMSE-016-26, Decision on a Policy, Licensing and Technical Framework for Remotely Piloted Aircraft Systems (RPAS) in Certain Frequency Bands, <a href="https://gazette.gc.ca/rp-pr/p1/2026/2026-12-12/html/notice-avis-eng.html" rel="noopener">Canada Gazette, Part I, Vol. 160, No. 50, December 12, 2026</a>. ISED, <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/official-publications/information/regulations-reference-rbr/rbr-1-technical-requirements-operation-mobile-stations-aeronautical-service" rel="noopener">RBR-1, Technical Requirements for the Operation of Mobile Stations in the Aeronautical Service</a>. ISED, <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-standards-procedures-rsp/rsp-100-certification-radio-apparatus-and-broadcasting-equipment" rel="noopener">RSP-100, Issue 12</a> (August 2019), sections 1 and 4.1. ISED Certification and Engineering Bureau, <a href="https://ised-isde.canada.ca/site/certification-engineering-bureau/en/wireless-equipment-standards-knowledge-center/radio-standards-specifications" rel="noopener">Radio Standards Specifications list</a>. RTCA, DO-362, Command and Control (C2) Data Link Minimum Operational Performance Standards (MOPS) (Terrestrial), December 17, 2020.
</div>

<!--faq-->
### Does my drone control-link radio need ISED certification in Canada?
Not under an RSS at the moment. Decision D17 of ISED's November 2026 RPAS framework decision declined to create a Radio Standards Specification for 5030-5091 MHz, and section 1 of RSP-100 limits that procedure to Category I equipment subject to an RSS or to broadcasting equipment technical standards. The substantive requirements sit in RTCA DO-362A, applied through conditions of licence for ground stations and through RBR-1 for licence-exempt aircraft stations. ISED has said an RSS may follow once a band plan is set.

### What is the power limit for RPAS equipment in the 5030-5091 MHz band?
The decision adds item 31 to Schedule II of RBR-1 listing 5030-5091 MHz for RPAS command and non-payload communications as primary and licence-exempt, with output power capped at 10 watts. Paragraph 78 of the decision says antenna gain is outside RBR-1's scope, so no gain figure is specified.

### Which commercial mobile bands may a drone use in Canada?
Decision D23 permits RPAS aerial user equipment in five bands: 600 MHz, 700 MHz, AWS-1, AWS-3 and PCS. D24 defers 800 MHz cellular, 2500 MHz, 3500 MHz, 3800 MHz, AWS-4, the 700 MHz public safety band and the non-competitive local licensing, wireless communication service and access licensing spectrum to targeted consultations. D21 prohibits aerial base stations, whether tethered or untethered.

### Do I need a Canadian Representative for a drone sold into Canada?
For each certification held by an applicant whose company address is outside Canada, yes. Section 4.1 of RSP-100 ties the requirement to the certification application rather than to the aircraft. A radio operating only in 5030-5091 MHz has no RSS and therefore no certification or IC number today, so nothing requires an appointment. The cellular, Wi-Fi and short-range radios in the same aircraft are certified, and each IC number needs its own representative letter.

### Does licence-exempt mean my equipment does not need to be certified?
No. RSS-210 equipment is licence-exempt and Category I, and certification is required before it may be marketed in Canada. Only Category II equipment is outside the certification requirement. RPAS aircraft stations in 5030-5091 MHz sit outside the certification regime because no RSS applies to the band, not because the station is licence-exempt.
<!--/faq-->

If you manufacture RPAS equipment outside Canada and need a Canadian Representative for the certified radios in your aircraft, the [Canadian Representative service](/canadian-representative-service/) is US$499 per certification for a ten-year term; see [pricing](/pricing/).
