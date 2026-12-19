# AI SEO Blog and Content Cluster Generator

**Future Interns | Prompt Engineering Task 3 (2026)**

A reusable prompt system that turns a local business and its customers' real questions into a
connected set of SEO blogs.

## Business chosen

**SEO blog strategy for a beauty parlour in Lohegaon, Pune.** Curl Craze Beauty Parlour is a real
local parlour, owned by my aunt and featured with permission.

## The content pack

| Item | Keyword or purpose |
|---|---|
| [Pillar blog: Beauty Parlour in Lohegaon, Pune](curl-craze-seo/pillar-blog.md) | beauty parlour in Lohegaon Pune |
| [Blog 1: Hair Spa at a Parlour](curl-craze-seo/blog-1-hair-spa.md) | hair spa benefits and side effects |
| [Blog 2: First Time Waxing](curl-craze-seo/blog-2-first-time-waxing.md) | first time waxing |
| [Blog 3: Is a Facial Safe?](curl-craze-seo/blog-3-facial-safety.md) | is facial safe for skin |
| [Blog 4: Eyebrow Shapes](curl-craze-seo/blog-4-eyebrow-shapes.md) | eyebrow shapes |
| [Keywords and search intent](curl-craze-seo/keywords-and-intent.md) | Why each keyword was chosen |
| [Blog outlines](curl-craze-seo/blog-outlines.md) | H1 to H3 structure of every blog |
| [Content cluster plan](curl-craze-seo/content-cluster.md) | Links, page titles and URLs |

## How the cluster works

```mermaid
flowchart TD
    P[Pillar: Beauty parlour in Lohegaon, Pune]
    P <--> A[Hair spa]
    P <--> B[First time waxing]
    P <--> C[Is a facial safe?]
    P <--> D[Eyebrow shapes]
    P --> E[DM to ask or book]
```

The pillar targets people looking for a parlour nearby. Each supporting blog answers one worry, then
links back to the pillar. The links help readers find the next answer and help search engines see
that the pages belong together.

## Prompt workflow

| Step | Prompt | Output |
|---|---|---|
| 1 | [Business brief](prompts/01-business-brief.md) | Checked facts about the business |
| 2 | [Keywords and intent](prompts/02-keyword-intent.md) | Keyword map |
| 3 | [Cluster and outlines](prompts/03-cluster-outline.md) | H1 to H3 outlines and links |
| 4 | [Blog writer](prompts/04-blog-writer.md) | Full blogs |
| 5 | [Local SEO](prompts/05-local-seo.md) | Natural city and area wording |
| 6 | [Final review](prompts/06-review.md) | Facts, links and readability checked |

## What makes it trustworthy

- Keywords come from Google's own search suggestions, not from invented search volumes.
- Key health and hygiene advice links to its source.
- There are no fake reviews, no "best parlour" claims and no promised rankings.
- Facts that only the owner knows are listed below, not guessed.

## Before publishing on a live website

Ask the owner to confirm the current package price, opening hours, full address, and which eyebrow
method and wax the parlour uses. Add real photos, with permission from anyone who appears in them.

## Use it for another business

Fill in the [business brief](prompts/01-business-brief.md) and run the prompts in order. The same
steps work for a clinic, a coaching institute or any other local service.

## Who did what

I chose the business and the four customer worries behind the supporting blogs. **Claude**
collected the search suggestions and wrote the prompts and blogs.
