# Features

ModBox adds a focused set of moderation tools directly into Reddit. The feature set is organized around the core moderation workflow: review item, decide action, apply reason, and move on quickly.

## Moderation Overlay

The main overlay appears when you click the `MOD ACTIONS` button on a post or comment.

### Post and comment actions

This is where moderators choose removal reasons and apply the standard moderation actions for posts and comments.

- approve
- remove (with or without a configured reason)
- spam
- add usernotes

Removal reasons are configured in the ModBox settings UI and stored in the subreddit wiki, so moderators can keep a consistent set of rule-based responses without retyping the same wording each time. See [[Removal Reasons]] for the full guide.

### User actions
The user tab can be used for:

- ban or unban users
- set or edit flair


### Quick Actions
Quick actions provide ready-made buttons for common moderator workflows. These are customizable per subreddit through wiki-driven configuration.

### Playbooks
Playbooks are multi-step workflows that can bundle several moderation actions together in one click. For example, a playbook may remove an item, add a usernote, ban a user, and send modmail in a single action.

## Inline Action Pills

ModBox adds buttons next to usernames on posts and comments.

| Pill | Purpose |
| --- | --- |
| `N` | User notes editor |
| `H` | User history * |
| `P` | User profile view |
| `R` | Comment nuke / reply-tree removal * |
| `RC` | Repost Checker * |
| `ML` | Modlog display |

\* enabled in `Extension Settings`

These buttons are designed to keep moderation context close to the relevant user or item.

^ See also: [[Pill Buttons]]

## Queue Management

ModBox includes queue management features that work on moderation listings and queue pages.

### ModBox Queues Box

The ModBox Queues Box is a compact control panel for moving between moderation queues and keeping track of pending work. It shows queue counts, provides quick links to supported queues, and exposes controls for queue layout and settings.

See [[Queues Box]] for a detailed guide.

### Queue bar features
- list context and filters
- item selection for bulk actions
- approve/remove/spam across selected items
- live queue counts and status feedback
- modlog display under queue items

### Bulk moderation benefits
This is useful for reviewing large amounts of content quickly and reducing repetitive clicks during a busy moderation session.

## Usernotes

Usernotes are a major part of ModBox's feature set.

### Supported behavior
- view existing notes
- add notes with note types
- edit or delete notes
- work with Toolbox-compatible note formats
- support native Reddit modnote reading in some contexts

This makes ModBox compatible with the common notes style used by many moderators and Toolbox-based setups.

## User History and Profile Views

The user analysis tools help inform decision-making before acting on a user.

### User history
The history popup can show:

- account age
- karma overview
- post/comment patterns
- top domains or subreddits
- suspicious trend indicators

### User profile
The profile modal makes it easier to browse:

- overview
- recent posts
- recent comments

without leaving the current moderation context.

## Removal Config

ModBox can read and save removal reasons from wiki pages, which allows subreddits to use custom structured categories.

Benefits include:

- standardized removal reasons across moderators
- clearer records for moderation actions
- support for Toolbox-compatible removal config layouts
- Default notes, and note-types, can be configured per reason and sub-reason. 

## Canned Replies

Canned replies provide quick reusable responses for comment or modmail flows.

Typical uses:

- common removal explanations
- standardized moderator/non-moderator messages
- repeated replies without retyping the same text

## Theme and UI Options

ModBox supports a modern moderation interface with settings for:

- light and dark mode
- auto theme detection
- queue bar layout behavior
- notification preferences
- display options for some panels

## Repost Checker and Link Helpers

Some extension modules also add supporting tools such as:

- repost checking for content review
- modbox link generation and link handling
- update checking and release information
- about page utilities

These are optional but can improve workflow when used in moderation-heavy environments.

## Toolbox Compatibility

ModBox is designed to be compatible with Toolbox-based workflows. It supports:

- Toolbox-style removal reason config
- Toolbox-style usernotes
- familiar button positioning and action patterns

This compatibility is a key part of the project's design, especially for moderators already using existing Toolbox setups.

---

See also: [[Quick Start]], [[Configuration]], [[Using ModBox]]
