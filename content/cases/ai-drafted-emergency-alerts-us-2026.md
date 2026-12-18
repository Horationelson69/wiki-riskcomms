---
publish: true
title: AI-Drafted Emergency Alerts (US, 2026)
description: US emergency managers already draft alerts with chatbots off the books; one AI rewrite fixed a weak flood warning while an AI hurricane graphic misled
created: 2026-10-28
modified: 2026-12-18
tags:
  - case-study
  - united-states
  - emergency-alerts
  - public-warning
  - generative-ai
  - human-in-the-loop
  - warning-fatigue
  - ai-disclosure
---

# AI-Drafted Emergency Alerts (US, 2026)

## Crisis Card (Quick Reference)

| **Attribute**         | **Value** |
| --------------------- | --------- |
| **Organization**      | N/A: US state and local emergency management agencies in general, not one organisation |
| **Date**              | 28 October 2026 (Grist and WIRED publication; syndicated by Stacker in December 2026) |
| **Crisis Type**       | AI-assisted public warning |
| **Severity**          | Not rated: a practice issue rather than a single incident |
| **Primary Channel**   | Wireless emergency alerts and text alerts; social media graphics |
| **Duration**          | N/A |
| **Response Time**     | N/A |
| **Outcome**           | Ongoing. Experts quoted say it is too early to tell how AI content affects confidence in government warnings |
| **Reputation Impact** | Unknown |

## What Makes This Case Distinctive

There is no single failure here. The case gathers one practice, emergency managers using chatbots to write public warnings, and shows it working well and badly in the same month. It also starts from an uncomfortable premise: humans are often poor at writing alerts under pressure, which is exactly why AI looks attractive.

## Timeline

### Background: when humans got the warning wrong

- **2016**: two neighbouring California counties issued a "voluntary" and a "mandatory" evacuation for the same wildfire
- **After the 2017 Thomas Fire**: Santa Barbara County sent its mudslide warning to people in the wildfire voluntary evacuation zone, telling them to stay alert and be ready to leave. Many read it as optional, and some would not evacuate twice in a month. The debris flow killed 23 people and injured more than 160
- **2019, Australia**: the bushfire warning phrase "Watch and Act" was later found by government to have caused significant confusion, because people did not know what it meant
- **January 2025**: erroneous evacuation alerts reached Los Angeles residents during the wildfires, and the county's emergency management director apologised

### October 2026: the AI examples

- **Hurricane Isaias** made landfall on the Gulf Coast as a Category 3 storm. An Alabama county emergency manager used a chatbot to produce a graphic of a possible "sting jet" of high winds. In the words of Laura Myers (University of Alabama), it did what he asked but was not meteorologically accurate. A meteorologist flagged it to her
- **San Juan County, New Mexico**: Grist gave a real flood alert the county had sent about the San Juan River to Jeannette Sutton (University at Albany). She ran it through a model from the start-up EM1, trained on her warning research, and had a rewrite in seconds
- **Syracuse, New York** (date not given in the source): a public employees' union sued the local government for using an AI service to answer non-emergency 911 calls

## Response Analysis

### What Worked

- [x] **The flood alert rewrite.** The original read, in full: "Breeched banks. The water is rising. EVACUATE NOW. McGee Park open for people and pets, RV." The rewrite named the county as sender, gave the flood location, told people in a named area to leave for higher ground, warned against walking or driving through floodwater, kept the shelter and pointed to an official update source. It also fixed the misspelling of "breached"
- [x] **Drafting kept separate from sending.** Rob Dale (Ingham County, Michigan) has drafted practice alerts with AI and would let a chatbot draft real ones, but wants to keep control of the send. His case for AI is the rare, panicked moment, when an official who last sent an alert fifteen years ago cannot recall the training
- [x] **Quality at speed.** Sutton says emergency managers on her courses often bring high-quality alerts drafted in seconds with ChatGPT or Gemini
- [x] **Restraint at vendor level.** EM1 reports contracts with around a hundred agencies and school districts, yet none uses it to automate extreme weather alerts. They use it for planning and internal preparation

### What Failed

- [ ] **Hazard accuracy.** The Isaias graphic looked authoritative and was wrong on the science. Nobody with meteorological competence checked it before release
- [ ] **Shadow use without policy.** Most agencies do not permit generative AI, yet every expert interviewed believed it is already widely used. Sarah Miller (Pierce College) said staff use personal or free accounts. A ban nobody follows leaves no review step at all
- [ ] **The reviewer is the weak point.** An experienced emergency manager can judge a chatbot draft. An inexperienced one rushing an urgent alert cannot
- [ ] **Volume.** Faster drafting could mean more alerts, sooner, which feeds the warning fatigue that undermined the Montecito messaging
- [ ] **Perceived authenticity.** "AI-generated content does not feel authentic," said Ginny Katz (HazAdapt). Audiences already sceptical of AI or of government may turn away from agencies seen publishing AI material, and the Syracuse lawsuit shows the pushback can come from inside government too

## Key Lessons

_These lessons were drawn with AI assistance (Claude) from the Grist reporting. They have not been tested with a client._

1. **Assume the chatbot is already in use.** Write a usage policy with a review step, because a ban only pushes drafting onto personal accounts
2. **Let AI check, let a named person send.** The strongest example in the case is AI auditing a weak human draft against warning-message criteria, followed by an accountable official approving the release
3. **Treat hazard content as its own risk.** Wording errors and science errors fail differently. Maps, graphics and forecast claims need a subject-matter check, not only a communication check
4. **Ration the alerts.** Faster production needs a threshold and volume rule, or speed turns into fatigue
5. **Disclosure is a credibility decision.** Page Center-supported research by Yang (Alice) Cheng and colleagues, with Philippe Borremans, found that clear disclosure of AI involvement raised public confidence, especially when the message made human oversight visible

## Framework Application

| **Framework** | **Application** | **Effectiveness** |
| ------------- | --------------- | ----------------- |
| Warning message research (Jeannette Sutton, University at Albany; external, not a RiskComms framework) | Used to train EM1's model; the San Juan rewrite added sender, location, who must act, how to act safely and where to find updates | High in this one example, on Sutton's own judgement; no field test reported |
| [[cerc-framework]] (CDC; external, not a RiskComms framework) | The Isaias graphic met "be first" and failed "be right": speed without subject-matter review | Low in the Isaias example |
| Human in the loop (general principle, no single owner) | Dale's draft-but-I-send stance; EM1 clients keep alert release manual | Partial: practised by some, bypassed by shadow use |

## Related Cases

- [[itaewon-crowd-crush-2022]]: warnings that existed but did not lead to action, from the receiving end rather than the drafting end

## Sources

- [Grist: Would you trust an emergency alert written by AI? (Jake Bittle, 28 October 2026, co-published with WIRED)](https://grist.org/extreme-weather/emergency-alert-written-by-ai-trust/)
- [East Bay Times: syndicated edition via Stacker, 11 December 2026](https://www.eastbaytimes.com/2026/12/11/would-you-trust-an-emergency-alert-written-by-ai/)
- [Santa Barbara Independent: public survey on Montecito debris flow communication failures (cited by Grist)](https://www.independent.com/2018/06/14/public-survey-exposes-montecito-debris-flow-communication-failures/)
- [Royal Commission into National Natural Disaster Arrangements: report (cited by Grist)](https://oia.pmc.gov.au/sites/default/files/posts/2022/11/Royal%20Commission%20into%20National%20Natural%20Disaster%20Arrangements%20-%20Report%20%20%5Baccessible%5D.pdf)
- [Page Center, Penn State: Building trust in AI during crises (Yang Alice Cheng)](https://pagecenter.psu.edu/blog/building-trust-in-ai-during-crises-why-ethical-design-matters)

---

_Last updated: 2026-12-18 | Part of the [Crisis Communication Wiki](https://wiki.riskcomms.com)_
