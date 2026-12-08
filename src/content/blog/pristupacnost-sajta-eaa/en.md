---
title: "European Accessibility Act: a checklist for small business websites"
description: "The EAA has applied since June 2025, including to non-EU shops selling to EU consumers. Who is covered, what it requires, what enforcement looks like in 2026, and a 10-point website checklist."
date: 2026-12-08
tags: ['accessibility', 'EAA', 'e-commerce', 'compliance']
---

Short answer: if your website sells products or services to consumers in the EU, the European Accessibility Act (EAA) most likely applies to you — wherever your company is based — unless you are a microenterprise (fewer than 10 employees and turnover or balance sheet of €2 million or less). Your site and checkout must be usable by people with disabilities: with a screen reader, with a keyboard only, with enlarged text. In practice, that is measured against WCAG at level AA.

The rules have applied since 28 June 2025, and 2026 brought the first market scans, regulator inspections and a court order with daily penalties. Below: who is covered, what the law actually asks for, and a ten-point checklist you can go through with your developer.

## What is the European Accessibility Act?

The EAA is EU Directive 2019/882. It requires a defined set of products and services to be accessible: computers and phones, ATMs, banking services, ticketing, e-books and — the part that matters to most small businesses — **e-commerce services sold to consumers**. The official overview is on [Your Europe](https://europa.eu/youreurope/business/selling-in-eu/selling-goods-services/accessibility/index_en.htm).

According to [AccessibleEU's 26 November 2026 update](https://accessible-eu-centre.ec.europa.eu/content-corner/news/accessibleeu-highlights-progress-and-challenges-accessibility-across-europe-2026-11-26_en), every member state has now transposed the directive, but compliance with digital accessibility requirements is still inconsistent. Each country sets its own penalties.

## Does the EAA apply to my business?

The EAA looks at who you sell to, not where you are registered: it applies to EU-based and non-EU businesses offering services to consumers in the EU ([iubenda, March 2026](https://www.iubenda.com/en/help/179096-eaa-compliance-2/)). A UK, US or Serbian shop shipping to customers in Germany is in scope.

| Your situation | Does the EAA apply? |
| --- | --- |
| Online shop selling to EU consumers, 10+ employees or over €2M turnover | Yes |
| Same shop, but a microenterprise | Not formally — but prepare anyway |
| B2B-only platform | Generally no — the EAA covers consumer services |
| Brochure site with no online sales (a clinic, a studio) | No, unless it provides another covered service |
| Selling only outside the EU | No, though your local law may have its own rules |

**The microenterprise exemption.** Per the [Irish regulator CCPC's guidelines](https://www.ccpc.ie/business/enforcement/accessibility/european-accessibility-act-guidelines-for-microenterprises/), a microenterprise employs fewer than 10 people and has an annual turnover or balance sheet total of no more than €2 million, and the EAA's obligations for **services** don't apply to it. Note that microenterprises that manufacture, import or distribute covered *products* get no blanket exemption. And growth changes things: cross the threshold and you are in scope, while marketplaces and larger B2B partners increasingly write accessibility into their contracts.

## What does the EAA actually require from a website?

The directive sets functional goals — content must be perceivable, operable, understandable and robust. The technical benchmark is **EN 301 549**. The version currently cited references **WCAG 2.1 AA**. The new EN 301 549 v4.1.1, published on 2 September 2026, moves to **WCAG 2.2 AA** and adds criteria such as Focus Not Obscured, Target Size and Accessible Authentication. It only carries presumption of conformity once it is cited in the Official Journal, which [Deque expects around 22 January 2027](https://www.deque.com/blog/en-301-549-v4-1-1-is-final-what-changed-what-it-means-and-what-you-should-do/). If you are building something new today, target WCAG 2.2 AA from the start.

Service providers also have to publish **accessibility information** (Annex V of the directive): typically an accessibility statement or a section in your terms that explains how the service meets the requirements and how users can get help.

## Is the EAA actually being enforced?

For the first year, regulators mostly educated and warned. That is shifting ([Deque](https://www.deque.com/blog/early-signs-of-eaa-enforcement-across-europe/), [SiteCockpit, September 2026](https://www.sitecockpit.com/en/blog/eaa-enforcement-europe-one-year)):

- **Netherlands:** the ACM ran a market scan of about 100 large online shops in March 2026.
- **Sweden:** the PTS opened its first inspections of e-commerce services.
- **Germany:** since summer 2025, shops have been receiving private [warning letters](https://www.haendlerbund.de/de/news/aktuelles/abmahnwelle-bfsg) (*Abmahnungen*) under competition law.
- **France:** on 4 June 2026 the court in Caen ordered Carrefour to make its website and app accessible within six months, with a €500-per-day penalty for delay, and rejected the argument that 71% conformance was enough ([Silktide](https://silktide.com/blog/second-eaa-ruling-4-june-2026/)). A similar claim against an Auchan subsidiary was dismissed in Lille; the associations have appealed.

For a small shop the most likely consequence today isn't a headline fine. It is a customer complaint, a demand from a marketplace or partner, or sales quietly lost to people who can't get through your checkout.

## The 10-point accessibility checklist

1. **Alt text** — every product image has a meaningful `alt`; decorative images get an empty one.
2. **Colour contrast** — at least 4.5:1 for body text. Light grey on white is the usual offender.
3. **Keyboard-only use** — menu, filters, cart and checkout all work with Tab, Enter and Escape.
4. **Visible focus** — you can always see where focus is. `outline: none` without a replacement is a bug.
5. **Labelled forms** — every field has a visible label, and errors say what went wrong and how to fix it, not just a red border.
6. **Logical headings** — one H1, then H2 and H3 in order. Screen-reader users navigate by them.
7. **Page language** — correct `lang` attribute on every language version.
8. **Zoom to 200%** — text reflows without clipping or horizontal scrolling.
9. **Not colour alone** — "out of stock" or an error is never signalled only by red.
10. **Accessible overlays** — a cookie banner, chat widget or newsletter pop-up that can't be closed by keyboard blocks the whole site.

Plus: captions for videos with speech, and a published accessibility statement.

**A word on overlay widgets.** Plugins that promise compliance with one line of JavaScript don't fix the HTML underneath. If a button has no accessible name or a field has no label, the widget doesn't change that. Fixes belong in your components and design.

## How can I test my site in 10 minutes?

- **Keyboard:** put the mouse away and try to find a product, add it to the cart and reach payment using only the keyboard.
- **Zoom:** zoom the browser to 200% and look for overlapping or missing content.
- **Automated scan:** run Lighthouse (Chrome DevTools → Lighthouse → Accessibility), WAVE or axe DevTools. Automated tools catch only part of the issues, so the keyboard test still matters.

In my work on React and Astro projects, accessibility is cheapest when it lives in the component layer from day one: build the button, form field and modal correctly once and every page inherits it. Retrofitting a finished site works, but it takes longer. If you are choosing a stack for a new site, see [Next.js vs Astro for small business websites](/blog/nextjs-ili-astro/). And if you are wondering whether AI assistants can help with the grunt work, I wrote about [how I use Claude Code as a frontend developer](/blog/kako-koristim-claude-code/) — useful for audits, but every fix still needs a human check.

## FAQ

**Is a 100 Lighthouse accessibility score enough?**
No. It means the automated checks found nothing they know how to detect. Keyboard and screen-reader testing are still needed.

**What if I'm a microenterprise?**
The service obligations don't apply to you. The basics — contrast, keyboard access, labelled forms — are cheap, though, and they protect you when you grow or when an EU partner asks.

**Do I need an accessibility statement?**
If you are in scope, yes: Annex V requires you to publish information about how your service meets the accessibility requirements.

**Which WCAG version should I target?**
WCAG 2.1 AA is today's legal baseline; WCAG 2.2 AA is where EN 301 549 is heading. For new work, build to 2.2.

This article isn't legal advice: if you're unsure how the EAA applies to your business, ask a lawyer familiar with the countries you sell to.

---

Selling to EU customers and not sure where your site stands? [Request a free website check](/website-development/#compliance) and mention accessibility in your message — I'll tell you what's critical and how to fix it.
