# TR: Trust and transparency

Who is behind a page and a site, and whether a reader can tell. Which rules apply depends on the
site profile; publisher-only requirements are never imposed on a service business.
Content Pal source: `includes/class-bcp-site-profile.php` and the content audit at
ai-o-content-pal `52ac1da`.

## Site profiles

| Profile | Page checks | Corrections policy |
| --- | --- | --- |
| news_publisher | byline, author bio, dates | required |
| blog_editorial | byline, author bio, dates | optional |
| business_services (default) | none at page level | not checked |
| local_business, ecommerce_retail, travel_accommodation, directory_marketplace, education_training | none at page level | not checked |

Every profile gets the site checks TR-001 to TR-003.

## Site level

### TR-001 About page
- Severity: suggestion
- Method: needs-data
- Applies to: all profiles
- Check: the site has an About page that says who runs it, what they do and, for a business, where they operate.
- Why: readers and quality raters look for who is responsible for a site (PL-012, PL-013).
- Source: Content Pal site profile `site_checks: about`.

### TR-002 Contact details
- Severity: suggestion
- Method: needs-data
- Applies to: all profiles
- Check: a reachable contact route: a contact page with an email, phone or form, and an address where the business has one.
- Source: Content Pal site profile `site_checks: contact`.

### TR-003 Consistent identity
- Severity: suggestion
- Method: needs-data
- Applies to: all profiles
- Check: the business or publisher name is the same across the site, the footer and the About page, and matches its registrations (for example the ABN name) where shown.
- Source: Content Pal site profile `site_checks: identity`.

### TR-004 Editorial and corrections policy
- Severity: suggestion
- Method: needs-data
- Applies to: news_publisher (required), blog_editorial (optional)
- Check: a page explaining how content is made, reviewed and corrected, and how readers report errors.
- Source: Content Pal site profile `corrections`.

### TR-005 AI and automation disclosure
- Severity: suggestion
- Method: judgement
- Applies to: sites that publish AI-assisted content where readers would expect to know
- Check: the site explains how automation is used and that people review it.
- Why: Google's "How" question asks for this disclosure where readers would reasonably expect it (PL-013).
- Source: Google helpful-content guidance; AI-O house style.

## Page level

### TR-010 Byline
- Severity: suggestion
- Method: deterministic
- Applies to: news_publisher, blog_editorial; articles on other profiles where readers would expect an author
- Check: the article names a real author or the business as author.
- Not flagged: service, product and location pages.
- Why: Google's "Who" question; fabricated or anonymous authorship lowers trust (PL-013).
- Source: Content Pal site profile `page_checks: byline`.

### TR-011 Author bio
- Severity: suggestion
- Method: needs-data
- Applies to: news_publisher, blog_editorial
- Check: the author has a bio or author page showing relevant experience. The bio must be true: no invented names, headshots or credentials (ED-012).
- Source: Content Pal site profile `page_checks: bio`.

### TR-012 Published and updated dates
- Severity: suggestion
- Method: deterministic
- Applies to: news_publisher, blog_editorial
- Check: the article shows when it was published and, if changed materially, when it was updated. The updated date changes only for a real update (PL-019).
- Source: Content Pal site profile `page_checks: dates`.

### TR-013 Sources cited
- Severity: suggestion
- Method: judgement
- Applies to: article
- Check: factual claims a reader may want to check link to the source.
- Why: clear sourcing is part of Google's expertise questions (PL-012).
- Source: Google helpful-content guidance; AI-O house style.
