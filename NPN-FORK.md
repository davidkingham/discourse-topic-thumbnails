# NPN fork of Topic List Thumbnails

This is the Nature Photographers Network fork of
[discourse/discourse-topic-thumbnails](https://github.com/discourse/discourse-topic-thumbnails).
NPN installs this repo's `main` branch on the forum instead of the upstream component.

## What's different

- **Message lists never get a thumbnail layout.** With `enable_outside_topic_lists` on, upstream
  renders `/u/:username/messages` as thumbnail cards, which hide who a conversation is with.
  The fix is in `javascripts/discourse/services/topic-thumbnails.js` (`isPrivateMessagesRoute`),
  covered by a system spec. Offered upstream as
  [discourse/discourse-topic-thumbnails#101](https://github.com/discourse/discourse-topic-thumbnails/pull/101).
  If that merges, switch NPN back to the upstream component and archive this fork.
- **Masonry works on very narrow screens.** Upstream works out zero columns when the list is
  narrower than 300 px (a screen under about 322 px), so every topic lands in the same spot. The fix
  is in `javascripts/discourse/lib/masonry-calculator.js` (`numColumns`), covered by a system spec.
  Not offered upstream yet, so check for it before switching back to the upstream component.
- `about.json` name says "(NPN fork)" so it's easy to tell apart in the admin.
- `.github/workflows/sync-upstream.yml` and a `workflow_dispatch` trigger on the test workflow.

## Staying in sync

Every Monday the **Sync upstream** workflow merges upstream `main` into the `upstream-sync`
branch, runs the full theme test suite on it, and fast-forwards `main` only if the tests pass.
You can also run it by hand from the Actions tab.

If it fails, GitHub emails you and `main` is left alone, so NPN keeps running the last good
version. Two ways it can fail:

- **Merge conflict:** upstream changed the same lines. Locally: `git fetch upstream`,
  `git merge upstream/main`, resolve, run the tests, push `main`.
- **Tests red:** look at the linked Discourse Theme run. It may be upstream or core breakage
  rather than our change; compare with upstream's own CI before touching the fix.

GitHub turns off scheduled workflows in a repo with no activity for 60 days. If the Actions
tab shows Sync upstream as disabled, re-enable it there.
