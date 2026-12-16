# CP: Completeness and leftovers

Whether a page is finished, and whether anything from the drafting process was left in it. Most of
these are deterministic, and Content Pal already checks them before a generated page is used.
Content Pal source: `includes/class-bcp-editorial-quality.php` and
`docs/administrator-guide-editorial-checks.md` at ai-o-content-pal `52ac1da`.

Applies everywhere below: text inside `code`, `pre`, `kbd`, `samp` or `textarea` is never flagged.
An article about Markdown or prompts may show these things on purpose.

### CP-001 The page ends unfinished
- Severity: blocker
- Method: deterministic
- Applies to: all
- Check: the last heading has nothing under it; the last sentence of ten words or more stops part-way (ends on "the", "of", "such as", a comma or a semicolon); or the last paragraph introduces something that never follows ("Here are the steps:").
- Not flagged: a page that ends with an image, figure, embed, form or button; a last paragraph ending on a number, a question or a closing quotation mark.
- Fix: write the missing section or sentence (do not just delete the heading), or regenerate.
- Why: a reader sees a broken page.
- Source: Content Pal `ending_findings()`.

### CP-002 Placeholder or template marker
- Severity: blocker
- Method: deterministic
- Applies to: all
- Check: `[Insert Business Name]` style brackets, `{{first_name}}`, "lorem ipsum", "TODO:" in visible text.
- Not flagged: a placeholder inside code or a quotation, or beside words like "prompt", "template", "example" or "replace"; a literal `[[shortcode]]`; "[Continue reading]".
- Fix: replace with the real detail, or remove the sentence.
- Why: it shows the page was never finished.
- Source: Content Pal `placeholder_findings()`.

### CP-003 AI or tool message left in the page
- Severity: blocker
- Method: deterministic
- Applies to: all
- Check: "Sure, here is the article", "Here is the revised article:", "As an AI language model", "Note to the editor:", or a line of the writing prompt.
- Not flagged: "Editor's note:" and "Note to the reader:" written for readers.
- Fix: delete it.
- Why: it tells every reader the page was machine-written without review (PL-013).
- Source: Content Pal `instruction_findings()`.

### CP-004 Chat-style opening or closing
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: a first or last paragraph that reads like a chat reply: "I hope this helps", "Would you like me to...", "I can't give legal advice".
- Not flagged: these phrases are sometimes written by people on purpose, so this never holds a page.
- Fix: cut it or rewrite it for a reader.
- Why: it reads as unreviewed AI output.
- Source: Content Pal administrator guide, suggestions.

### CP-005 Broken markup
- Severity: blocker
- Method: deterministic
- Applies to: all
- Check: an unclosed heading or link, or a list left open.
- Fix: close it, or regenerate.
- Why: it can break the layout of everything after it.
- Source: Content Pal `markup_findings()`.

### CP-006 Markdown shown as text
- Severity: blocker for headings, links and code fences; suggestion for bold, code spans and lists
- Method: deterministic
- Applies to: HTML pages
- Check: `## Next steps`, `[our guide](https://...)`, three backticks, `**bold**` visible to readers.
- Not flagged: anything inside code elements; a table header such as "# of units".
- Fix: rewrite it as HTML.
- Why: the page looks broken.
- Source: Content Pal `normalise_markdown()`, `markup_findings()`.

### CP-007 Empty page or bad encoding
- Severity: blocker
- Method: deterministic
- Applies to: all
- Check: no body text, or invalid text encoding (garbled characters).
- Fix: regenerate or re-enter the text.
- Source: Content Pal administrator guide.

### CP-008 Heading with no text under it
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: a heading followed only by an image, button, embed or form, and no words.
- Fix: add a sentence that says what the reader gets from it.
- Source: Content Pal administrator guide, suggestions.

### CP-009 Repeated paragraph or heading
- Severity: suggestion
- Method: deterministic
- Applies to: all
- Check: the same paragraph or heading appears twice.
- Fix: keep one.
- Source: Content Pal `repetition_findings()`.

### CP-010 Planned section missing
- Severity: suggestion
- Method: deterministic
- Applies to: briefed or generated content
- Check: a section in the brief or outline does not appear. A missing last section can mean the draft was cut short.
- Fix: write it, or remove it from the brief.
- Source: Content Pal `section_coverage_findings()`.

### CP-011 Conclusion that only repeats
- Severity: suggestion
- Method: judgement
- Applies to: article
- Check: a very short conclusion, or a last paragraph that only restates the introduction.
- Fix: end on the reader's next step or the key decision, or cut it.
- Source: Content Pal prose rules and administrator guide.

### CP-012 A title promise the page does not keep
- Severity: suggestion
- Method: deterministic
- Applies to: article
- Check: the title promises a count ("7 ways", "5 mistakes") and no list or run of headings on the page has that many items.
- Fix: deliver the number, or change the title.
- Source: Content Pal `TITLE_PROMISE`.
