# PL: Platform policy summaries

Google's rules, summarised in our own words with a link to the official page. These change: each
rule has a last-reviewed date and is reviewed every 3 months, or sooner when the
[AdSense policy change log](https://support.google.com/adsense/answer/9336650) posts a change.

An audit that cites a PL rule reports a risk signal. It never says a page or site complies with,
or will be approved under, any of these policies (ED-017).

Only content rules are summarised here. Ad placement, invalid clicks, ad code, ads.txt, payments,
privacy and consent are out of scope for an editorial audit.

## Sources

| Page | Last updated (as shown) | Read |
| --- | --- | --- |
| [AdSense Program policies](https://support.google.com/adsense/answer/48182?hl=en) | 4 August 2026 | 2026-12-16 |
| [Google Publisher Policies](https://support.google.com/adsense/answer/10502938?hl=en) | not shown; Google is moving these to a new Publisher Policies Help Center | 2026-12-16 |
| [AdSense policy change log](https://support.google.com/adsense/answer/9336650) | newest entry November 2026 | 2026-12-16 |
| [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) | 5 October 2026 | 2026-12-16 |
| [Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies) | 23 November 2026 | 2026-12-16 |

## Publisher and AdSense content

### PL-001 Valuable inventory: no low-value pages
- Severity: blocker on a page meant to carry ads; suggestion otherwise
- Method: judgement
- Applies to: sites that run or plan to run AdSense
- Check: the page has real publisher content. Google does not allow its ads on pages with no content or low-value content, pages under construction, or pages that exist only for navigation or alerts.
- Related: ED-001, ED-004.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-002 Content outweighs ads
- Severity: suggestion
- Method: needs-data
- Applies to: sites that run AdSense
- Check: ads do not outnumber or outweigh the page's own content, and the page is not published only to show ads.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en ; https://support.google.com/adsense/answer/48182?hl=en
- Last reviewed: 2026-12-16

### PL-003 Copied or embedded content needs added value
- Severity: blocker on a page meant to carry ads; suggestion otherwise
- Method: judgement (needs-data to find the source)
- Applies to: all
- Check: content copied or embedded from elsewhere carries the publisher's own commentary, curation or added value. Framing another site's content without permission is excluded from AdSense.
- Related: ED-002, PL-011.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-004 Misrepresentation and deceptive practices
- Severity: blocker
- Method: judgement
- Applies to: all
- Check: the page does not misstate who made it, its purpose or what it offers; does not claim a false affiliation or endorsement; does not entice under false pretences or make "get rich quick" style promises.
- Related: ED-010 to ED-017.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-005 Unreliable and harmful claims
- Severity: blocker
- Method: judgement
- Applies to: all
- Check: no health claims that contradict authoritative medical consensus, no climate claims that contradict scientific consensus, and no demonstrably false claims that could undermine trust in elections.
- Related: ED-020, PL-012.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-006 Dangerous, derogatory or shocking content
- Severity: blocker
- Method: judgement
- Applies to: all
- Check: no hate, harassment, threats, promotion of self-harm or violence, animal cruelty, or gratuitously shocking material.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-007 Sexually explicit content
- Severity: blocker
- Method: judgement
- Applies to: all
- Check: no sexually explicit material, and no adult themes presented as family content.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-008 Illegal content and copyright
- Severity: blocker
- Method: judgement
- Applies to: all
- Check: no content that infringes copyright or other legal rights (including images used without a licence), no counterfeit goods, and nothing that enables dishonest behaviour such as fake documents or covert tracking.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

### PL-009 Easy, honest navigation
- Severity: suggestion
- Method: needs-data
- Applies to: sites that run AdSense
- Check: the site is easy to navigate; nothing styled as a menu or download link is really an ad; links lead to content that exists; no unwanted redirects, forced downloads or pop-ups that block navigation; the page delivers what the link or ad promised.
- Source URL: https://support.google.com/adsense/answer/48182?hl=en
- Last reviewed: 2026-12-16

### PL-018 Supported language
- Severity: suggestion
- Method: deterministic
- Applies to: sites that run AdSense
- Check: the page's content is mainly in a language AdSense supports.
- Source URL: https://support.google.com/adsense/answer/10502938?hl=en
- Last reviewed: 2026-12-16

## Google Search quality

### PL-010 People-first content
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: the page gives original information, reporting, research or analysis; is substantial for its topic; does not just copy or rewrite other sources; has descriptive headings that do not exaggerate; has no sloppy errors. Warning signs: made mainly to attract search visits, many unrelated topics at scale, mainly summarising others, trend-chasing without expertise, promising an answer that does not exist.
- Related: ED-001, ED-002, ED-004, ST-014.
- Source URL: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Last reviewed: 2026-12-16

### PL-011 Scaled content abuse
- Severity: blocker when a set of pages matches; suggestion for a single page
- Method: needs-data (it is about many pages, not one)
- Applies to: sites, and sets of generated pages
- Check: many pages made mainly to rank, unoriginal and of little value, however they are made. Google's examples: generative AI or similar tools producing many pages without adding value, scraped or synonym-swapped content, stitched-together content.
- Not flagged: AI use as such. The concern is scale without value.
- Related: ED-002, ED-003; Content Pal audit rubric `scaled_content_risk`.
- Source URL: https://developers.google.com/search/docs/essentials/spam-policies
- Last reviewed: 2026-12-16

### PL-012 E-E-A-T and YMYL
- Severity: suggestion
- Method: judgement
- Applies to: all; stricter for health, finance, safety and societal-welfare topics
- Check: the page shows experience, expertise, authoritativeness and, above all, trustworthiness: clear sourcing, author or site background, no easily verified factual errors. YMYL content must be highly accurate and match expert consensus.
- Not flagged: E-E-A-T is not itself a ranking factor; it is a way to judge quality, so audits use it as a lens, not a score.
- Related: ED-014, ED-020, TR-010 to TR-013.
- Source URL: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Last reviewed: 2026-12-16

### PL-013 Who, how and why
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: Who made it is clear (bylines where readers expect them; no fabricated author profiles, headshots or credentials). How it was made is disclosed where readers would expect it, including AI or automation and why it was used. Why: it exists mainly to help people.
- Related: TR-005, TR-010, TR-011, CP-003.
- Source URL: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Last reviewed: 2026-12-16

### PL-014 Doorway pages
- Severity: blocker when a set of pages matches
- Method: needs-data
- Applies to: location and service pages most often
- Check: near-duplicate pages built to rank for similar queries (for example one per suburb) that funnel visitors to the same place.
- Related: ED-003.
- Source URL: https://developers.google.com/search/docs/essentials/spam-policies
- Last reviewed: 2026-12-16

### PL-015 Keyword stuffing
- Severity: suggestion
- Method: deterministic pre-screen, then judgement
- Applies to: all
- Check: unnatural or out-of-context repetition of keywords or numbers, including lists of cities or suburbs.
- Source URL: https://developers.google.com/search/docs/essentials/spam-policies
- Last reviewed: 2026-12-16

### PL-016 Thin affiliation
- Severity: suggestion
- Method: judgement
- Applies to: pages with affiliate links
- Check: the page adds its own value (original reviews, testing, comparisons, pricing, navigation) beyond the merchant's descriptions.
- Source URL: https://developers.google.com/search/docs/essentials/spam-policies
- Last reviewed: 2026-12-16

### PL-017 Hosting third-party content to borrow rankings
- Severity: suggestion
- Method: judgement
- Applies to: sites that publish sponsored or partner content
- Check: third-party content is not hosted mainly to take advantage of the site's ranking. Third-party content alone is fine; syndication, user content and editorial columns are named exceptions.
- Source URL: https://developers.google.com/search/docs/essentials/spam-policies
- Last reviewed: 2026-12-16

### PL-019 No fake freshness
- Severity: suggestion
- Method: judgement
- Applies to: all
- Check: published or updated dates change only when the content really changes.
- Related: TR-012, ST-042.
- Source URL: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Last reviewed: 2026-12-16

### PL-020 Hidden text and misleading functionality
- Severity: blocker
- Method: deterministic pre-screen, then judgement
- Applies to: all
- Check: no text or links hidden from people but present for search engines (white on white, off-screen, zero size); no page claiming a tool or service it does not deliver.
- Not flagged: accordions, tabs, tooltips and screen-reader text.
- Source URL: https://developers.google.com/search/docs/essentials/spam-policies
- Last reviewed: 2026-12-16
