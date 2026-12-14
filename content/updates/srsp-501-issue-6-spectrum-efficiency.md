---
title: SRSP-501 Issue 6: A Spectrum Efficiency Floor for UHF Radios
description: ISED published SRSP-501 Issue 6 on November 26, 2026, replacing an issue dated October 2004. New systems must deliver one voice channel per 12.5 kHz.
h1: SRSP-501 Issue 6: what the new UHF land mobile band plan does to an RSS-119 certification
short: SRSP-501 Issue 6
type: update
date: 2026-12-14
updated: 2026-12-14
---

<div class="answer" markdown="1">
ISED published <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/srsp-501-technical-requirements-land-mobile-and-fixed-radio-services-operating-bands-4061-430-mhz" rel="noopener">SRSP-501, Issue 6</a>, Technical Requirements for Land Mobile and Fixed Radio Services Operating in the Bands 406.1-430 MHz and 450-470 MHz, on November 26, 2026, and announced it by Gazette Notice SMSE-015-26 in the Canada Gazette, Part I, on December 5, 2026. It replaces Issue 5, dated October 2004 and revised in December 2017. The headline addition is a minimum spectrum efficiency requirement: a system has to deliver at least one voice channel, or the 9.6 kbps data equivalent, in 12.5 kHz of channel spacing. SRSP-501 is not a certification standard and nothing about it invalidates an IC number. It is the document your customer's licence is assessed against, and <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-equipment-standards/radio-standards-specifications-rss/rss-119-land-mobile-and-fixed-equipment-operating-frequency-range-2741-960-mhz" rel="noopener">RSS-119</a>, which is the certification standard for this equipment, points at it for channelling plans and ERP limits.
</div>

## What Issue 6 changes

The preface lists five changes. Mentions of the redeployment plan policy are gone. Minimum spectrum efficiency requirements are in. ISED adds protection for the mobile-satellite service and for distress and safety systems at 406-406.1 MHz, which is dedicated to that use. Under ITU-R Resolution 205, no new fixed or land mobile assignments will be made in the 406.1-406.2 MHz guard band immediately above it. Provisions on geographic separation between co-channel systems are new, and the remaining changes are editorial.

Channel spacing itself is unchanged. Channels are spaced 25 kHz, 12.5 kHz or 6.25 kHz apart, and the series designations follow that spacing: A and D at 25 kHz, B and E at 12.5 kHz, C and F at 6.25 kHz. Base stations are capped at 125 watts ERP. Fixed point-to-point links are generally expected to use directional antennas with at least 9 dB of gain over a half-wave dipole, also at 125 watts ERP or less. Such a link may be authorised with up to six voice channels and 90 kHz of necessary bandwidth in each direction.

The geographic separation provision is the one a system designer will notice. The minimum separation between co-channel base stations of different networks is calculated so that a 38 dBμV/m protected contour and a 21 dBμV/m interference contour do not overlap. Public safety systems get a 20 dB carrier-to-interference ratio and an 18 dBμV/m interference contour for the proposed station.

## The efficiency floor, in plain terms

Paragraph 24 sets the floor at one voice channel, or 9.6 kbps for a digital system, in 12.5 kHz of channel spacing. Meeting the equivalent in 6.25 kHz is encouraged rather than required.

A radio that only operates at 25 kHz spacing delivers one voice channel in 25 kHz. That is half of what the floor asks for. It is still a certifiable radio, and it is still a lawful radio in an existing standard system. It is no longer a radio a Canadian customer can build a new standard system around in these bands.

If you sell UHF land mobile equipment into Canada, your catalogue probably splits into three groups: radios that are 12.5 kHz capable, radios that are 6.25 kHz capable, and legacy wideband-only radios that have been selling into replacement demand. Issue 6 closes new-system demand for that third group without saying a word about certification.

## Why a band plan reaches your certification

RSS-119 is the certification standard for land mobile and fixed equipment in the 27.41-960 MHz range. Equipment under it is Category I, which means a certificate issued by a certification body is required before the equipment may be marketed in Canada. Paragraph 9 of SRSP-501 says the same thing from the other direction: equipment used for land mobile or fixed systems in these bands shall be certified in accordance with the current RSS-119.

Two cross-references carry the SRSP into the test lab, not just to the licensing counter. Section 2.2 of RSS-119 and its tables cite SRSP-500, 501, 502, 504, 505, 506, 507, 511 and 512 for channelling plans and ERP limits. The band plan supplies numbers that the certification standard does not carry itself. Amendment 2 to RSS-119, issued July 28, 2025, then rewrote section 5.6 on occupied bandwidth larger than the authorised bandwidth, so that it now covers any equipment for which the SRSP permits such a bandwidth — a certification requirement whose content is set by whichever SRSP applies.

An SRSP revision can therefore move a certification goalpost without any RSS being revised. You get no notice, no transition clock and no new issue number on the standard you filed against. Your certification body reads the current SRSP on the day it assesses your application. That is exactly the opposite of the pattern applicants are used to from <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-equipment-standards/radio-standards-specifications-rss/rss-gen-general-requirements-compliance-radio-apparatus" rel="noopener">RSS-Gen Issue 6</a>, where publication on July 30, 2026 started a stated one-year transition. We covered that one in [ISED publishes RSS-Gen Issue 6](/updates/rss-gen-issue-6-published/).

Fixed equipment gets a second route. Paragraph 59 says fixed system equipment with a necessary bandwidth greater than 16 kHz, which is to say wider than one voice channel, must be certified under section 1.4 and appendix B of RSP-101 rather than under RSS-119 alone. Paragraph 51 applies the same treatment to wider-bandwidth systems supporting broadcasting. If your product line straddles that 16 kHz boundary, the applicable procedure is not the same for every model, and the [certification process overview](/guides/ised-certification-process-overview/) is worth reading alongside the SRSP before you pick a filing route.

## What it does to equipment already certified

Nothing, directly. SRSP-501 governs systems and assignments, not certificates. Paragraph 2 says existing radio systems licensed as standard before Issue 6 was issued may continue to operate as standard, with extensions or modifications considered by ISED case by case, and new systems required to conform. There is no re-filing obligation and no recertification trigger in the document.

Your customers will still feel it. Your certified radio stays certified, and their existing system stays standard. A customer who wants to extend that system, add sites, or licence a new one now has a case-by-case conversation with ISED in which the efficiency floor is the relevant number. Where that customer bought wideband-only radios from you expecting to grow the fleet, they will probably raise the mismatch with your sales team before ISED raises it with them.

Table 3 of the SRSP carries a different warning. FRS, GMRS and GMRS-M devices certified under RSS-210 may use the frequencies listed there, and those frequencies are subject to a licensing moratorium. Equipment on a licence-exempt path in the same spectrum raises a separate question from the one this SRSP answers. Check which path your model actually sits on before assuming either.

## What this does not change about the representative

Section 4.1 of <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-standards-procedures-rsp/rsp-100-certification-radio-apparatus-and-broadcasting-equipment" rel="noopener">RSP-100</a> requires a Canadian representative wherever the applicant's company address is not within Canada. The requirement attaches to the applicant behind a certification, not to the standard the product was certified against, so an SRSP revision does not touch it. The appointment has to stay valid for as long as the product is offered on the Canadian market, which for land mobile equipment is usually a long time.

One thing does get slightly more likely. The representative is the address ISED writes to with enquiries about a certification, and a band plan revision tends to produce enquiries. Where an applicant holds several IC numbers across a product family, each number needs its own letter, as our [one representative letter per IC ID](/guides/one-representative-letter-per-ic-id/) guide sets out.

## What to do

- **Work out which of your models meet the floor.** One voice channel or 9.6 kbps in 12.5 kHz is the test. Sort the catalogue into compliant, 6.25 kHz capable, and wideband-only before a customer asks.
- **Tell your Canadian distributors which group is which.** They are the ones quoting new systems, and the floor applies to the system rather than the radio.
- **Ask your certification body which SRSP issue it is assessing against.** For a filing in progress in these bands, Issue 6 is now the current document, and no transition period says otherwise.
- **Check the 16 kHz boundary on fixed products.** Above it the procedure is RSP-101 section 1.4 and appendix B, not RSS-119 alone. A [certification body and test lab](/guides/how-to-choose-an-ised-certification-body-and-test-lab/) that works in these bands will tell you which route your model takes.
- **Do not re-file anything on the strength of this.** There is no recertification requirement in Issue 6, and the grandfathering in paragraph 2 is explicit.
- **Keep the representative appointment current regardless.** It is tied to the applicant and the certification, not to the band plan.

<div class="source" markdown="1">
**Sources.** ISED, <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/srsp-501-technical-requirements-land-mobile-and-fixed-radio-services-operating-bands-4061-430-mhz" rel="noopener">SRSP-501, Issue 6, Technical Requirements for Land Mobile and Fixed Radio Services Operating in the Bands 406.1-430 MHz and 450-470 MHz</a> (November 26, 2026), preface and paragraphs 2, 9, 24, 30, 51, 59 and 69-70, and table 3. ISED, Gazette Notice SMSE-015-26, Publication of SRSP-501, Issue 6, <a href="https://gazette.gc.ca/rp-pr/p1/2026/2026-12-05/html/notice-avis-eng.html" rel="noopener">Canada Gazette, Part I, December 5, 2026</a>. ISED, <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-equipment-standards/radio-standards-specifications-rss/rss-119-land-mobile-and-fixed-equipment-operating-frequency-range-2741-960-mhz" rel="noopener">RSS-119, Issue 12, Land Mobile and Fixed Equipment Operating in the Frequency Range 27.41-960 MHz</a> (May 28, 2015), sections 1.1, 2.2 and 5.6, amendment 1 (April 1, 2022) and amendment 2 (July 28, 2025). ISED, <a href="https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-standards-procedures-rsp/rsp-100-certification-radio-apparatus-and-broadcasting-equipment" rel="noopener">RSP-100, Issue 12</a> (August 2019), section 4.1.
</div>

<!--faq-->
### Does SRSP-501 Issue 6 mean my ISED certification is no longer valid?
No. SRSP-501 sets technical requirements for systems and frequency assignments, not for certificates. Paragraph 2 says systems licensed as standard before Issue 6 may continue to operate as standard, and the document contains no re-filing or recertification requirement. The certification standard for this equipment is RSS-119, and it has not been reissued.

### What is the minimum spectrum efficiency requirement in SRSP-501 Issue 6?
Paragraph 24 requires a system to provide at least one voice channel, or a 9.6 kbps data rate for a digital system, within 12.5 kHz of channel spacing. Meeting the equivalent efficiency in 6.25 kHz is encouraged but not required. A radio that operates only at 25 kHz spacing provides half that efficiency.

### Why does a band plan affect ISED equipment certification at all?
Because RSS-119 cross-references it. Section 2.2 and the tables in RSS-119 cite SRSP-500 through SRSP-512 for channelling plans and ERP limits, and amendment 2 of July 28, 2025 rewrote section 5.6 so that it applies to any equipment for which the applicable SRSP permits an occupied bandwidth larger than the authorised bandwidth. The SRSP supplies numbers that the certification standard does not carry itself.

### Does SRSP-501 Issue 6 change my Canadian Representative obligations?
No. Section 4.1 of RSP-100 requires a Canadian representative wherever the applicant's company address is outside Canada, and the requirement follows the applicant and the certification rather than the band plan. The appointment has to remain valid for as long as the product is offered on the Canadian market.

### Which certification procedure applies to wideband fixed equipment in these bands?
Paragraph 59 of SRSP-501 says fixed system equipment with a necessary bandwidth greater than 16 kHz must be certified under section 1.4 and appendix B of RSP-101. Below that bandwidth, certification under the current RSS-119 applies. Fixed links may be authorised with up to six voice channels and 90 kHz of necessary bandwidth per direction.
<!--/faq-->

If you manufacture UHF land mobile equipment outside Canada and need a Canadian Representative for an RSS-119 certification, the [Canadian Representative service](/canadian-representative-service/) is US$499 per certification for a ten-year term; see [pricing](/pricing/).
