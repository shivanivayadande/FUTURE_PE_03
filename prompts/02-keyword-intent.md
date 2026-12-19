# 2. Keyword and Intent Prompt

First type each service into Google and copy the suggestions and "People also ask" questions. Paste
them below, so the AI works from real searches.

```text
You are an SEO strategist for small local businesses.

BUSINESS BRIEF: {{brief}}
REAL SEARCH SUGGESTIONS: {{suggestions}}

Build a keyword map.
1. Use only keywords from the suggestions, or close variations. Mark variations as "variation".
2. Give each keyword an intent: local, informational, or commercial (comparing prices or options).
3. Choose ONE primary keyword for the pillar. It must combine the service and the location.
4. Choose one primary keyword for each of 3 to 5 supporting blogs. Match each to a customer worry.
5. No two pages may target the same primary keyword.
6. Reject keywords the business cannot honestly answer, and say why.
7. Do not state search volume or difficulty. You do not have that data.

Output a table: page, primary keyword, secondary keywords, intent, what the reader wants to know.
```
