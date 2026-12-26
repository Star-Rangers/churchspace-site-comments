# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
this repository.

## What this is

A repository with no code. It exists to host the GitHub Discussions that
[giscus](https://giscus.app) maps reader comments to for the church-space storyline thread of *Fian Ilchruinne* (the work formerly titled *Star Rangers*), the Communion of the Called's devotional overlay. Every page of that thread posts here on any domain that renders it, because the thread names this profile in star-rangers' `lib/storyline-threads.js`; since 2026-09-04 no domain uses it as its whole build board, and the thread itself is tier-gated to the contemplative editions rather than flagged private. The README says the same since 2026-10-26; until then its phrase *private storyline thread* described the same gating in older words. On GitHub this repository is a fork of the sister board.

Nothing here builds, tests or deploys. A pull request here changes `README.md`
or this file, and the Discussions are administered in the repository's
Discussions tab, not in git.

## What reads this repository, and what must not change

- **`dermot-r-cochran/star-rangers`** is the only consumer. Its
  `src/_data/giscus.js` registers this repository as the **`church-space`** profile
  with the repository id and four Discussion category ids hardcoded, and its
  `TECHNICAL-README.md` (*Discussion forum (giscus)*) is the authoritative
  description of the mapping. Four categories are mapped to page types and
  locked to Announcement format so only the giscus app can open threads in
  them: **Characters**, **Lore & Worldbuilding**, **Episodes Discussion** and
  **Journal**. Five more are open community categories: Announcements,
  General, Q&A, Theories & Predictions, Fan Creations.
- **Never rename, delete or recreate the four mapped categories, and never
  recreate this repository.** The ids are the identity giscus posts under; a
  new category or a new repository has new ids, and every existing thread is
  orphaned until `giscus.js` is repointed.
- **A thread's identity comes from star-rangers, not from here.** Characters,
  lore, glossary, codex and journal pages map by pathname; chapters and
  per-viewpoint scene pages map by a permanent `comment_id` in their front
  matter, which moves with the content when chapters are renumbered. Nothing
  in this repository decides which page a thread belongs to.
- **A reader's activity here can lock a page there** (added 2026-12-26).
  By Dermot's ruling of 2026-11-10 (in star-rangers' `CLAUDE.md`), a page
  locks once someone other than him comments on, replies in or reacts to its
  thread. That repository's `scripts/lock-pages.js`, run by hand, reads the
  discussions on both boards, ignores bots, and lists the pages to lock; with
  `--write` it adds them to `lib/locked-pages.json`. It counts a reaction only
  when run with a `GITHUB_TOKEN`. It finds the page from the thread's title,
  so a page thread that has been retitled no longer matches, and it sees only
  what is on the board when it runs.
- **The README's *Taking part* section (added 2026-11-12, two days after the
  sister board's) restates what star-rangers already says and rules nothing
  of its own.** Its moderation sentence is the note under every page's
  *Discussion* heading (`src/_includes/base.njk`, Dermot's ruling of
  2026-09-04), and the rest follows that ruling's account of giscus. If the
  note changes there, the README follows. The few house lines this board has
  are in the welcome post Dermot posted on 2026-10-28 (discussion #4). A
  fuller set of house rules or a code of conduct would be a policy document,
  which the same ruling leaves to him to write; don't add one here.
  The section's paragraph on starting a thread by hand (added 2026-11-23)
  restates the welcome post's invitation and the category split in the
  first bullet above, and rules nothing either; if a category's format
  changes in the Discussions tab, that paragraph follows. It leaves
  Announcements unnamed because that category's format (GitHub's default
  keeps it to maintainers) can't be read from the API and wasn't checked.
- **Which board a page posts to is settled by the live build, so check it on
  a live page and not only in `giscus.js`.** A page of the thread
  (`/lore/communion-of-the-called/` on church-space.site) should carry
  `data-repo` for this repository, and a main-sequence chapter on the same
  domain the sister board's. The ids matching proves only the first half: a
  contemplative clone whose `deploy.conf` still sets
  `GISCUS_PROFILE=church-space` puts its whole build on this board
  (star-rangers `TECHNICAL-README.md`, *A second, separate forum for one
  domain*), and the README's sentence about the shared board is then untrue
  of that domain until the line is removed there.
- **`scripts/fetch-giscus-ids.js` is an older copy of the star-rangers script
  of the same name and cannot run here**: it looks for `../src/_data/giscus.js`,
  which this repository does not have. The authoritative copy is
  `star-rangers/scripts/fetch-giscus-ids.js` (`npm run fetch-giscus-ids`
  there), which has since gained a `--repo` flag for targeting this
  repository from that checkout. Don't develop the copy here.

## Related repositories

The map of Dermot's public repositories and what crosses between them is
`RELATED-REPOSITORIES.md` in `dermot-r-cochran/star-rangers`; this section
names only this repository's own neighbours (added 2026-09-29 at his
direction).

- **`dermot-r-cochran/star-rangers`** — the site whose pages post here, as
  above. Comments are switched off per build there (`COMMENTS_ENABLED`), never
  here.
- **`Star-Rangers/sciencefiction-site-comments`** — the sister board and the
  shared pool every general-tier page posts to, which this repository was
  forked from. Same shape, same rules, its own ids.
