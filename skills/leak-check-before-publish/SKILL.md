# Leak Check Before Publish

Use when: anything about a paid product is about to become public — a
showcase repository, a preview page, a sample file, a demo link, a social
post with an attachment.

## The failure this prevents

A license does not stop a download. If the full paid file sits in a public
place, anyone can take it, and the store is competing with its own free copy.
Deleting the file later is not enough: version history, forks, clones, and
cached preview links keep serving it.

## Rules

- Showcase is not stock. Public pages carry covers, feature lists, prices,
  and buy links. Paid contents live only in the store delivery and the
  owner's private files.
- Check the current tree and the full history. A file removed in the latest
  commit but present in an earlier one is still public.
- Check every surface, not just the obvious one: repositories, preview
  pages, file-hosting links, embedded demos, and attachments sent earlier.
  A temporary link is public to anyone holding it until it expires.
- Sample means sample. A free preview shows part of the product, clearly
  labelled, never the complete deliverable with a different name.
- If a leak is found, close it completely: replace the public artifact with
  a clean one that never contained the paid file, delete the exposed one,
  and verify the old paths return not-found. A tidy-up commit on top of a
  leaked history is not a fix.
- After closing a leak, audit the neighbouring surfaces in the same session
  and report what was exposed, for how long, and what now returns not-found.

## Checklist

1. List every public surface that mentions this product.
2. For each surface, list the actual files a stranger can download.
3. Search history, not only the latest state, for paid filenames.
4. Confirm preview links are expired, revoked, or contain only samples.
5. Open the public page as a stranger would. Try the download.
6. Record the check: date, surfaces checked, result.

## Failure pattern

A showcase repository held the complete product files next to an
all-rights-reserved license, because uploading them was the fastest way to
show the work. Sales stayed at zero while the same files were free to
download. The files were deleted, but history still served them, so the
repository had to be replaced with a clean one containing only a readme and
a license. Lesson: the check belongs before the first upload, and history
is part of the surface.
