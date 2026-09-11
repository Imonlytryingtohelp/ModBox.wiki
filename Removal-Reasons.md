# Removal Reasons

Removal reasons are the standard comments/modmails moderators use when removing a post or comment. They help explain why something was removed and keep moderation decisions consistent across a subreddit.

Some subreddits use a short list of common reasons, while others use a larger set with more detail. ModBox can work with either setup, and it can read Toolbox-style wiki data as well as its own config format.


## What they can do in ModBox

ModBox lets you use removal reasons directly from the moderation overlay and queue actions. A moderator can choose a reason, add a note if needed, and complete the removal without retyping the same explanation over and over.

ModBox supports several useful patterns:

- single reason selection for simple removals
- multiple selections when a post or comment matches more than one rule
- default note text tied to a specific reason or sub-reason
- compatibility with Toolbox-style reason layouts


## How to configure them

Removal reasons are configured in the ModBox settings UI. Open the settings modal for your subreddit, go to the Removal Reasons tab, and use the editor there to add, reorder, enable, or delete reasons.

From that tab, moderators can set fields such as:

- the reason title and key
- whether the reason is active
- the target type for posts or comments
- default note text or suggested usernotes
- flair, lock, and reply behavior
- Toolbox-style body settings when needed


The actual data is still stored in the subreddit wiki, which is why it can be backed up, restored, or shared with other moderators in the usual wiki workflow. In most subreddits this stored at:

- `modbox/removalreasons`

If your subreddit already uses Toolbox-style moderation config, ModBox can also read that existing format when loaded through the settings flow.

---

See also: [[Configuration]], [[Features]], [[Quick Start]], [[Settings GUI]]
