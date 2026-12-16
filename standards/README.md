# Standards

Every editorial rule AI-O applies lives here, once. Skills, the ChatGPT bundle and
Content Pal's generated rules file are built from these files or cite them by ID.
Nothing else may restate a rule in its own words.

## Files and ID prefixes

| File | Prefix | Covers | Whose words |
| --- | --- | --- | --- |
| [editorial.md](editorial.md) | ED | Usefulness, originality, evidence, claims, YMYL caveats | Ours |
| [completeness.md](completeness.md) | CP | Unfinished pages, placeholders, AI leftovers, broken markup | Ours |
| [style.md](style.md) | ST | Spelling, AI tells, link text, titles, meta descriptions, dates | Ours |
| [trust.md](trust.md) | TR | Who is behind a page and a site: bylines, about, contact, corrections | Ours |
| [policy.md](policy.md) | PL | Summaries of Google AdSense, Publisher and Search policies | Google's, summarised and linked |

IDs are never reused. A retired rule keeps its ID with `Status: retired` and a reason.

## Rule format

```markdown
### ED-000 Short name of the rule
- Severity: blocker | suggestion
- Method: deterministic | judgement | needs-data
- Applies to: all | article | service | location | news | ... (and site profiles, when it matters)
- Check: what to look for, in one or two sentences
- Not flagged: cases that look like a breach and are not
- Fix: what the writer should do
- Why: the reason the rule exists
- Source: where it came from (Content Pal file at a commit, a Google page, or "AI-O house style")
```

PL rules add two fields:

```markdown
- Source URL: the official page
- Last reviewed: YYYY-MM-DD (review every 3 months)
```

## Severity

The same two levels Content Pal uses, so findings mean the same thing everywhere.

- **blocker**: a reader would see the page as broken, unfinished or untrue, or it carries a claim
  nobody supplied. Hold the page until a person fixes it or records a reason to publish anyway.
- **suggestion**: worth a look. Never holds a page.

## Method

- **deterministic**: a pattern a script can find. Content Pal already checks these in PHP.
- **judgement**: needs a reader, human or model, to decide.
- **needs-data**: needs evidence from outside the page, such as Search Console, a crawl or the
  site's other pages (the AI-O Marketing connector supplies these).

## Two lines every audit keeps

1. Findings are editorial risk signals. No audit states or implies Google, AdSense, policy or legal
   approval or compliance, and none predicts it.
2. Platform policy is summarised in our own words with a link. Style guides and policy pages are
   never copied.

## Defaults

- Locale: Australian English (en-AU), unless the site or the run says otherwise.
- Site profile: business services, unless the site is a publisher, blog, local business or retailer.
