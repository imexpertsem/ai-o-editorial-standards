# ST: House style

How AI-O copy reads. These are our own rules, written in our own words. Where a rule came from
Content Pal it says so; where it is new it says "AI-O house style".
Content Pal source: `includes/class-bcp-editorial-quality.php` and
`includes/class-bcp-locale-style.php` at ai-o-content-pal `52ac1da`.

## Spelling and language

### ST-001 One spelling convention, Australian English by default
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: the page uses one convention throughout. Default en-AU (same forms as en-GB): -ise/-yse (organise, analyse), -our (colour), -re (centre, litre), doubled consonants (travelled), "licence" and "practice" as nouns, "license" and "practise" as verbs. en-US and en-CA when the site or run is set to them.
- Not flagged: names, quotations, product names and US spellings in a quoted source.
- Fix: correct the slipped words.
- Why: mixed spelling reads as careless and as machine-written.
- Source: Content Pal `spelling_rule()`, `BCP_Locale_Style`.

### ST-002 Follow the place the page is about
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: when the keyword, brief or page names a place, units, currency, laws and examples suit that place, even if the site's default locale is different.
- Source: Content Pal `market_context()`.

## How copy reads

### ST-010 No stock phrases or AI tells
- Severity: suggestion (flag when two or more different ones appear; one alone is ordinary English)
- Method: deterministic
- Applies to: all
- Check: "in today's fast-paced world", "in the ever-evolving landscape of", "it's important to note", "when it comes to", "delve into", "unlock the power of", "navigate the complexities", "look no further", "whether you're a", "in conclusion", "at the end of the day", "game-changer", "elevate your", "cutting-edge", and the "it's not just X, it's Y" construction.
- Fix: say the specific thing instead.
- Why: they add no information and mark copy as generated.
- Source: Content Pal `STOCK_PHRASES`.

### ST-011 No spaced dashes as asides
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: an em or en dash with spaces used as a parenthetical aside ("the Perth climate – including sea air – means").
- Not flagged: a dash in a number range (9–5) or a date range.
- Fix: use a comma, a colon, brackets or a new sentence.
- Why: the most persistent tell in generated copy.
- Source: Content Pal `dash_rule()`.

### ST-012 Start each section with its point
- Severity: suggestion
- Method: judgement
- Applies to: article, service
- Check: sections open with what they are about, not a preamble.
- Source: Content Pal prose rules.

### ST-013 Readable sentences
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: average sentence length and reading ease, measured on paragraphs and list items only (not headings). Flag sentences over about 30 words.
- Fix: split the longest sentences.
- Source: Content Pal `BCP_Readability` via `advisory_findings()`.

### ST-014 Headings describe, not exaggerate
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: headings and titles say what the section or page covers, without shock or exaggeration.
- Why: Google's helpful-content guidance names exaggerated headings as a warning sign (PL-010).
- Source: AI-O house style.

### ST-015 Numbers, units and dates
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: numbers one to nine in words and 10 and above in figures, except measurements, prices, percentages and dates, which always use figures; metric units with a space (5 kg, 20 m); dates as "16 December 2026"; currency with its symbol and no trailing ".00" for whole amounts.
- Source: AI-O house style.

### ST-016 Plain words over jargon
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: technical terms are explained the first time they appear, or replaced with plain words; abbreviations are spelled out on first use.
- Source: AI-O house style.

## Links

### ST-020 Link text names the destination
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: link text describes where it goes in a few natural words. Never "click here", "read more", "learn more", "here", a bare URL, or a whole sentence as the link.
- Fix: rewrite the link text ("our roof restoration process").
- Why: readers and search engines use link text to know what is behind it; it is also an accessibility requirement.
- Source: Content Pal prose rules.

### ST-021 Internal links
- Severity: suggestion
- Method: needs-data
- Applies to: article, service
- Check: the page links to the site's most relevant related pages, and relevant pages link to it.
- Not flagged: a missing link never holds a page.
- Fix: add links; the AI-O Marketing `internal_link_opportunities` tool proposes placements.
- Source: Content Pal administrator guide; AI-O Marketing internal link tools.

## Titles, slugs and meta descriptions

### ST-030 Title
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: about 60 characters or fewer; names the topic in the reader's words and keeps the main words of the keyword; no year unless the keyword has one; no number unless the keyword, brief or list length supports it; no hype word (ultimate, guaranteed, cheapest, unbeatable, world-class, number one, #1), and no "best" unless the keyword uses it.
- Not flagged: "best practice"; a year or number the owner supplied.
- Source: Content Pal `brief_rules()`, `hype_word()`, `TITLE_MAX`.

### ST-031 Slug
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: lowercase words from the title, hyphenated, no year unless the keyword has one.
- Source: Content Pal `brief_rules()`.

### ST-032 Meta description
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: 120 to 155 characters; one or two plain sentences on what the reader will learn or be able to do; no year, price, discount or guarantee unless supplied; does not end on an ellipsis.
- Source: Content Pal `brief_rules()`, `META_MIN`, `META_MAX`.

## Time

### ST-040 Wording that goes out of date
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: "this year", "last month", "next season", "just launched", "as of today" (one is enough); "currently", "recently", "nowadays", "these days", "brand new" (two or more).
- Fix: use the actual date, or rephrase so it stays true.
- Source: Content Pal `RELATIVE_TIME_STRONG`, `RELATIVE_TIME_WEAK`.

### ST-041 A past year written as upcoming
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: a year before the current one described with "will", "upcoming", "expected" or "next".
- Source: Content Pal `advisory_findings()`.

### ST-042 No year in a title or meta description
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: as ST-030 and ST-032. A year in the title dates the page and invites fake refreshes (PL-019).
- Source: Content Pal `date_context()`.
