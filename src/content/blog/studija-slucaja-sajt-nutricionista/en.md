---
title: 'Case study: a nutritionist website with an automated SEO blog'
description: 'How NutriFit, a Belgrade nutritionist''s site, is built: Astro, one clear path to a free first call, e-books, and a blog that ships weekly with AI drafts and expert review.'
date: 2026-11-24
tags: ['case study', 'web development', 'SEO', 'Astro']
---

Short answer: a nutritionist website that brings in clients needs three things — a clear offer with one primary call to action ("book a free intro call"), a fast site that works well on phones, and a blog that keeps answering the questions people type into Google. [NutriFit](https://nutrifitnatasa.com), a site for a nutritionist working in Belgrade, Loznica and online, follows exactly that recipe: built with Astro, five e-books, and a blog that has published roughly one new article a week since mid-October 2026.

Here's what the site contains, why it's structured the way it is, and what an "automated" blog looks like when the topic is health — where a mistake isn't just bad SEO, it's bad advice.

## What should a nutritionist website include?

People looking for a nutritionist usually arrive with a specific problem: insulin resistance, Hashimoto's, pregnancy, starting a baby on solids. Within seconds the site has to tell them who you are, where you work and what to do next.

So NutriFit stays short and focused:

| Page | Job |
| --- | --- |
| Home | who Nataša Aleksić is (a qualified dietitian-nutritionist), personalised meal plans in person and online |
| About | approach and credentials |
| Client stories | testimonials, with a note that results vary |
| E-books | five PDF guides: three paid, two free with no sign-up |
| Blog & Recipes | articles and recipes that pull in search traffic |
| Get started | one clear step: a free, no-obligation intro call |

The homepage title is "Nutritionist in Belgrade — Nataša Aleksić | NutriFit" (in Serbian). That's literally the search query plus a name — and a clear name tied to a place and a profession is what AI assistants pick up when they recommend someone. I covered that in [How to get your small business recommended by ChatGPT and Google AI](/blog/preporuka-chatgpt-google-ai/).

## Why two calls to action instead of one?

Not every visitor is ready to book. The site offers two paths:

1. **Primary:** book a free intro call — for people who already want a meal plan.
2. **Secondary:** "or start on your own" with the e-books — for people still researching.

The free guides work as a low-risk first touch. The paid ones — a 309-recipe cookbook, a pregnancy guide and a dairy-free weaning guide — earn revenue from readers who may never book a consultation. For a one-person practice, that's a website that makes money outside office hours.

## Why Astro instead of WordPress?

A nutritionist's site is content: articles, recipes, images, a couple of forms. No user accounts, no heavy server logic. For that profile I pick Astro: pages ship as finished HTML without unnecessary JavaScript, they load fast on mobile, and hosting costs little or nothing. NutriFit runs on Astro 7.1.6. The full reasoning is in [Next.js vs Astro for small business websites in 2026](/blog/nextjs-ili-astro/).

There's a less obvious reason too. An Astro blog is a folder of Markdown files. That's an ideal format for automation: a new article isn't a row in a CMS database, it's a plain file that a script or an AI agent can prepare — and that can be reviewed before publishing like any other code change.

## How does an automated SEO blog actually work?

"Automated" doesn't mean an AI writes and publishes whatever it likes. It means the repetitive part is automated while people keep the decisions:

1. **A topic plan** built from real searches: "insulin resistance meal plan", "Hashimoto's diet", "what to eat with morning sickness".
2. **A scheduled AI agent** picks the next topic every few days, researches sources and drafts the post in the site's format — title, description, headings, body.
3. **Expert review.** The nutritionist reads the draft and corrects anything inaccurate or out of line with how she works.
4. **Publishing** is a normal build and deploy, same as any other site change.

You can see the output on the blog: the first articles went live on 19 October 2026 and there were nine by mid-November, from a seven-day insulin-resistance menu to an evidence review on ashwagandha and the thyroid. Every article ends with a short "what didn't fit here" section that points to the matching e-book, so the blog drives sales, not just visits.

It's a close cousin of the setup I use for this site, which I described in [How I use Claude Code as a frontend developer](/blog/kako-koristim-claude-code/).

## Does Google penalise AI-assisted content?

Google doesn't penalise AI as a tool; it penalises content with no value. Its [guidance on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) says AI can help with research and structure, but generating many pages without adding value for users may violate the spam policy on scaled content abuse.

Since 1 October 2026, the same guide [explicitly says](https://ppc.land/google-tells-sites-to-manually-factcheck-all-ai-content-before-publishing/) it's critical to manually fact-check and review all AI-generated content before publishing — including titles, meta descriptions, structured data and image alt text. For health and nutrition this matters twice over: Google treats these as "Your Money or Your Life" topics and expects real expertise behind them.

That's why the trust signals on NutriFit's articles matter: the author's name at the end, a note that content doesn't replace medical advice, and — on the Hashimoto's article — a list of around fifteen sources including the NHS, the American Thyroid Association, PubMed and EFSA. AI makes writing faster; expertise is what makes it credible.

## What would I improve next?

A case study that only lists wins is an ad. Next on the list:

- **FAQ sections** in articles — short Q&As that Google and AI search engines quote easily.
- **Article-type metadata** on posts (they're currently marked as "website") and a unique share image per post.
- **A steadier rhythm** — one post a week rather than occasional bursts of three.
- **Search Console tracking** of which articles earn impressions and which lead to e-book sales and bookings.

## FAQ

**How much does a site like this cost?**
For a small practice, a brochure site with a blog typically costs from a few hundred to a few thousand euros depending on scope. See [How much does a small business website cost in 2026?](/blog/koliko-kosta-izrada-sajta/) for a breakdown.

**Do I have to write the blog posts myself?**
You don't have to start from a blank page, but you do need to read and sign off on every post. On health topics your expertise is what gives an article its value — to readers and to Google.

**Does this work for other professions?**
Yes: dentists, physiotherapists, therapists, vets, personal trainers — anyone whose clients search for answers before they book. The topic plan changes; the system stays the same.

**How soon does a blog start bringing traffic?**
It usually takes a few months before Google shows new articles consistently, which is why consistency beats volume.

---

Run a practice or small business and want a site that keeps working while you're with clients? [Request a quote](/website-development/) — I'll propose a setup with a blog that doesn't depend on whether you found time to write this week.
