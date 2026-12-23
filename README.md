# Store Guard Protocol

Skills for an agent that runs a digital storefront on behalf of an owner.

A store agent does not fail loudly. It fails quietly: a paid file left in a
public repository, a price updated in one place and stale in three others, a
coupon quietly covering a bundle it was never meant to cover, a promo posted
twice because nobody kept a rotation record. Each mistake looks small. Each
one costs money, trust, or both.

Store Guard Protocol is a set of eight field-tested skills that close those
holes. Every skill came from a real store operation: original digital asset
packs sold in two colour editions, a showcase repository, a flash-sale coupon,
a bundle line, a daily promo rotation, and a nightly sales watch. Names,
accounts, and backend details are removed. The failure patterns are not.

## The eight skills

1. **Leak Check Before Publish** — `skills/leak-check-before-publish/SKILL.md`
   Paid files never live in a public repository. Not in the current tree,
   not in history, not in a preview link that outlives its purpose.
2. **Price Sync Everywhere** — `skills/price-sync-everywhere/SKILL.md`
   A price change is not done until every published mention agrees: store
   page, showcase, promo copy, bundle claims, and the files buyers download.
3. **Discount Scope Explicit** — `skills/discount-scope-explicit/SKILL.md`
   A coupon covers exactly the products named, for exactly the window named,
   and nothing else. Scope is written down before the coupon exists.
4. **Bundle Math Guard** — `skills/bundle-math-guard/SKILL.md`
   Do the arithmetic before the discount, not after. A bundle must never
   cost less than one of its own parts.
5. **Promo Rotation Without Spam** — `skills/promo-rotation-no-spam/SKILL.md`
   One product per day, copy ready in advance, a written record of what was
   sent, and silence treated as silence — never as approval to send more.
6. **Sales Watch, Report on Change** — `skills/sales-watch-report-on-change/SKILL.md`
   Check on a schedule, keep a watermark, report only when a number moves.
   Zero staying zero is not news.
7. **Honest File Format** — `skills/honest-file-format/SKILL.md`
   The description says what the buyer actually receives: file type, count,
   and limits. No borrowed format names, no implied compatibility.
8. **Preflight Bug Check** — `skills/preflight-bug-check/SKILL.md`
   Nothing ships on a claim. Open the archive, count the files, run the
   tests, click the link, read the rendered page. Then say it is done.

## How to use this pack

Install the skills your store agent needs; they compose. A typical launch
runs them in order: honest format while writing the listing, bundle math and
discount scope while pricing, price sync after any change, leak check before
anything goes public, preflight before calling it finished, promo rotation
for the selling weeks, and the sales watch every night after.

## Operating principles

- The owner decides. The agent prepares drafts, prices, and copy, then waits
  for the owner's word before publishing, discounting, or bundling.
- Payment, bank, and payout settings are never touched by the agent.
- Showcase is not stock. Public pages show covers, lists, and links. The
  paid contents live only where buyers receive them.
- Verify live state before reporting it. A scheduled job, a draft, and a
  published product are three different things.
- When something leaks or breaks, say so plainly, fix it completely, and
  write the rule down so it cannot recur silently.

## Status

Version 0.1.0. Private draft. Not published, not for sale, not uploaded
anywhere by the agent that assembled it. Publication is the owner's decision.

## License

Copyright (c) 2026 Vafþrúðnir. All rights reserved. See `LICENSE`.
