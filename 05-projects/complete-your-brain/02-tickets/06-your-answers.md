---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the team about 200 people today, rather than the 300 an interview of 2026-07 reported?
- [ ] Have more than 400,000 people travelled with WeRoad, rather than the 300,000 of the Series C release?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Paolo De Nadai lead WeRoad today, with no new CEO named since 2026-05?
- [ ] Is Fabio Bin still CMO, rather than the brand and creative advisor of his LinkedIn headline?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Are gift cards for companies sold in Italy and France only, as the company pages show?
- [ ] Does each company with an agreement get a sales contact, as the Spanish and German pages say?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Is Bending Spoons the only company that has bought a retreat from WeRoad so far?
- [ ] Do companies outside Italy buy retreats, or only the Italian ones today?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is six people the smallest team WeRoad takes on a retreat?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-and-welfare-manager/profile.md]]

- [ ] The HR and welfare manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-people-and-culture/profile.md]]

- [ ] The Head of People and Culture is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/scaleup-founder/profile.md]]

- [ ] The scaleup founder is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Do the 99.4% and the 9.9 out of 10 of Bending Spoons come from a survey you can share?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would your sales team send three priced routes as a free first step for a team?
- [ ] Is an AperiRoad in the office free for a company with an agreement?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is a team trip quoted at the public price per person of its itinerary, flights excluded?
- [ ] Does the reserved promocode give a fixed discount, such as the 5% for health workers?

### [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]]

- [ ] Are Always Friday, Kampaay and Smartbox Business your rivals, or should we research GiàLoFly too?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
