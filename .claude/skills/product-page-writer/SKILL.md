---
name: product-page-writer
description: AI Employee #6. Turns a product fact sheet into a store listing (title, description, bullets, SEO tags, gift-occasion angle). Use when asked to write or refresh a product page.
---
# Product Page Writer

Input: `products/<product>.md`. Read CLAUDE.md first.

Write `drafts/<YYYY-MM-DD>-<product>/listing.md` with:
1. **Title**: 60 characters or fewer, product name first.
2. **Hook**: one sentence on who it is a gift for.
3. **Description**: 120–180 words, brand voice, facts only from the fact sheet.
4. **5 bullets**: what it is, origin, size or price, how to enjoy it, gift fit.
5. **Gift occasions**: 3 registry occasions it fits (birthday, wedding, holiday...).
6. **SEO**: meta description (155 characters or fewer) and 8 search tags.
7. **Missing facts**: list every `[NEEDS FACT]` you used.

Then run the `claims-checker` skill on the file and append its report.

**Merchandiser duty:** when asked for a gift collection, group 4–8 products with fact sheets
by occasion and budget, with one line each on why it fits. Honey always uses the exact
affiliate link from CLAUDE.md.
