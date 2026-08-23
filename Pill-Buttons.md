# Pill Buttons

ModBox adds compact buttons beside posts, comments, and usernames. The buttons available depend on the page, the type of item, and your extension settings.

## At a glance

| Button | What it does | Availability |
| --- | --- | --- |
| `N` | Opens the user's notes editor | Available when ModBox can identify the subreddit and user |
| `H` | Opens a brief user-history popup | Disabled by default; enable in Extension Settings |
| `P` | Opens the user's profile in a ModBox modal | Available when a user is present |
| `R` | Removes a comment and its loaded reply tree | Disabled by default; enable in Extension Settings |
| `RC` | Opens Repost Checker for the author's posts in the current subreddit | Disabled by default; enable in Extension Settings; posts only |
| `ML` | Shows the latest moderation log entries for the item | Available on posts and comments |
| `Q` | Opens the Quick Actions/PLaybooks view for the item | Available on posts and comments |

## User and item pills

### `N`: Notes

Opens the usernotes editor for the author. You can view existing notes, add notes, and edit or delete notes. ModBox uses the Toolbox-compatible note format.

### `H`: History

Opens a brief history popup for the author. It can show:

- account age and karma information
- submission and comment totals
- commonly used domains and subreddits
- percentages that help identify posting patterns
- links to search the user's posts by domain or subreddit

`H` is an optional pill and is disabled by default.

### `P`: Profile

Opens the author's profile in a ModBox modal. The modal provides Overview, Posts, and Comments views, sortable by subreddit, without leaving the current page.

### `R`: Comment Nuke

Appears on comments when enabled. It removes the selected comment and the reply tree that ModBox can load beneath it. The comment-nuke settings can also control whether distinguished moderator or administrator comments are skipped.

Use this carefully. Reddit may have collapsed replies that are not available to ModBox, so not every reply is guaranteed to be included.

`R` is an optional pill and is disabled by default.

### `RC`: Repost Checker

Appears on posts, not comments, when enabled. It opens a list of the author's recent submissions in the current subreddit and highlights possible reposts based on title and link similarity. The current post is excluded from the comparison list. 

Possible reposts cause an orange RC button. 

`RC` is an optional pill and is disabled by default.

### `ML`: Modlog

Opens the latest moderation-log entries for the post or comment. Use it to see recent moderation actions associated with that item, including who performed an action and when.

Due to reddit limitations, this may not work on older posts. 

### `Q`: Quick Actions

Opens the Quick Actions/Playbooks view for the selected post or comment. Quick Actions are configured separately and can run a commonly repeated moderation workflow without opening the full set of ModBox tabs.

See [[Configuration]] for Quick Action configuration.


## Enabling optional pills

1. Open a subreddit where ModBox is active.
2. Open the ModBox settings from the gear icon in the ModBox Queue Box.
3. Enable the relevant option:
   - **History button** for `H`
   - **Repost Checker button** for `RC`
   - **Comment Nuke button** for `R`
4. Save the settings.
5. Refresh the Reddit page or wait for the item controls to rebind.

The setting names may be shown with slightly different capitalization in different ModBox builds. The stored preference names are `historyButtonEnabled`, `repostCheckerButtonEnabled`, and `commentNukeButtonEnabled`.

## When a pill is missing

- Confirm that ModBox is enabled on the current subreddit and page.
- `R` only appears for comments; `RC` only appears for posts.
- `H` and `RC` require their settings to be enabled. `R` also requires its setting and a comment target.
- `N`, `H`, `P`, and `RC` need a resolvable username. `N` also needs a resolvable subreddit.
- `C` is limited to supported queue comments.
- Refresh the page after changing extension settings.

---

See also: [[Features]], [[Configuration]], [[Comment Nuke]], [[Using ModBox]]