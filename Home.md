# ModBox Wiki

ModBox is a Reddit moderation extension that brings Toolbox-style moderation tools directly into the Reddit interface. It is intended to help moderators work faster without leaving the page.

This wiki is organized as a GitHub Wiki-friendly reference for the main features, expected configuration pages, and day-to-day usage.

## At a Glance

- Moderation overlay for posts, comments, and users
- Inline moderator actions next to usernames
- Queue management tools for modqueue and similar listings
- Usernotes and history/profile tools
- Playbooks for multi-step moderation workflows
- Wiki-powered configuration for subreddit-specific settings
- Toolbox compatibility for common removal reasons and note formats

## Quick Links

- [[Quick Start]]
- [[Features]]
- [[Using ModBox]]
- [[Configuration]]
- [[Troubleshooting]]

## Typical ModBox Workflow

1. Install the extension and confirm it loads on a moderated subreddit.
2. Open the ModBox overlay from a post or comment.
3. Choose a removal reason, add a usernote, or run a quick action.
4. Use queue tools for bulk moderation across a list.
5. Customize wiki-powered settings for your subreddit.

## Common Wiki Pages

ModBox looks for wiki content in a few standard pages. These are the defaults used by the extension:

| Purpose | Wiki page |
| --- | --- |
| Removal reasons | `modbox/removalreasons` |
| Quick actions | `modbox/quickactions` |
| Playbooks | `modbox/playbooks` |
| Canned replies | `modbox/cannedreplies` |
| Extension settings | `modbox/extensionsettings` |
| Toolbox compatibility | `toolbox` |

If a page is not created, ModBox still works with its built-in defaults.

## Feature Summary

### Moderation overlay
Use the overlay from the MOD ACTIONS button to approve, remove, spam, ban, flair, or take user actions without switching away from the item.

### Inline pills
ModBox adds quick buttons such as:

- `N` for notes
- `H` for history
- `P` for profile
- `R` for comment/thread nuke
- `ML` for modlog

### Queue tools
The queue bar can be used to review items in modqueue, review filters, and apply batch actions.

### Usernotes and history
The extension supports Toolbox-style usernotes and adds user history/profile panels to help with moderation decisions.

### Playbooks and canned replies
These let moderators bundle common multi-step tasks and reusable replies into fast actions.

## Start Here

If you are new to ModBox, start with [[Quick Start]]. If you want the full feature list, jump to [[Features]].

---

Use the repository README for installation and release details outside of the wiki.
