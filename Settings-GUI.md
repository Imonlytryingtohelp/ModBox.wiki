# ModBox Settings GUI

The ModBox Settings GUI is an in-page editor for subreddit configuration and extension preferences. It opens as a modal over Reddit, so you can configure ModBox without leaving the page you are moderating.

## Opening the settings GUI

1. Open a subreddit where you moderate and ModBox is active.
2. Find the **ModBox Queues** box.
3. Click the gear icon.
4. Wait for the settings modal to load the current subreddit configuration.

The editor needs a subreddit context. If ModBox cannot determine one, open the settings from a supported subreddit page instead.

## Settings tabs

### Removal Reasons

Manage the reasons shown when removing posts or comments. Global settings include header and footer Markdown, PM subject templates, default send mode, ModTeam replies, locked removal comments, and automatic modmail archiving.

Individual reasons can be enabled, reordered, or deleted. You can configure their title, key, target type, send mode, post flair, suggested usernotes, sticky replies, lock behavior, and Toolbox-style body fields. Use **Add reason** to create one. The live parsed preview shows how ModBox interprets the body before saving. The **Flair** button loads available subreddit flair templates.

### Quick Actions

Create shortcuts for repeated moderation workflows. Each action can have a title, custom key, target type, comment body, and options for sticky comments, moderator distinction, ModTeam posting, and item locking.

Use **Add action** to create one or **Import from Toolbox** to import existing actions. Confirming the import overwrites existing actions; cancelling merges the import and skips duplicates. Quick Actions are stored in the subreddit wiki.

### Playbooks

Build multi-step workflows with **Add playbook**. Playbooks can be enabled, limited to posts or comments, set to require confirmation, and configured to stop on the first error.

Supported steps include removing or approving an item, adding a usernote, locking or unlocking an item, banning or unbanning a user, setting post or user flair, posting a comment, sending modmail, and distinguishing a comment. Expand or collapse playbooks while editing long workflows. Playbooks are stored in the subreddit wiki.

### Extension Settings

These settings control ModBox behavior in the browser.

#### ModBox behavior

- **Automatically close ModBox after a successful removal** closes the overlay after a completed removal.
- **Use ModBox overlay when clicking Reddit's native Remove button** routes Reddit’s native Remove control through ModBox.
- **Show old Reddit context popup button** enables the supported context control on old Reddit queue comments.

#### Comment tools

- **Show history button on comments** controls the `H` pill.
- **Show Repost Checker (RC) button** controls the `RC` pill on posts.
- **Show comment nuke button on comments** controls the `R` pill.
- **Show Generate ModBox ban links button on About page** adds the optional About-page link generator.
- **Skip moderator/admin distinguished comments when using Comment Nuke** changes which comments the `R` workflow skips.

#### Appearance

Choose **Auto**, **Light**, or **Dark** for the ModBox theme. Auto follows the current Reddit theme when available.

#### Queue bar

- **Open queue bar links in a new tab** controls where queue links open.
- **Queue bar scope** chooses the current subreddit, a specific moderated subreddit, or all queues through `r/mod`.
- **Fixed queue subreddit** selects the subreddit used by the specific-subreddit scope.
- **Queue bar link host** follows the current Reddit host or always uses `old.reddit.com` or `www.reddit.com`.
- **Use old Reddit for queue links** controls the Reddit interface used by queue navigation where supported.
- **Queue bar position** places the box at the bottom-left or bottom-right.

#### Canned replies

Enter a wiki page path for canned reply templates. Use a path for the current subreddit or an `r/Subreddit/pagepath` target for another subreddit you moderate.

## Saving changes

The save button at the bottom changes with the active tab:

- **Save removal reasons** saves the Removal Reasons tab to the subreddit wiki.
- **Save quick actions** saves Quick Actions to the subreddit wiki.
- **Save playbooks** saves Playbooks to the subreddit wiki.
- **Save settings** saves Extension Settings to ModBox’s settings storage.

You can enter an optional wiki revision note before saving wiki-backed tabs. ModBox displays a success or error message after saving. Unsaved changes are marked before you close the editor.

Use **Cancel** or **Close** to leave without saving the current edits.

## Wiki backup and restore

The Extension Settings tab includes optional wiki backup controls. Enter a target such as `extensionsettings` for the current subreddit or `r/Subreddit/extensionsettings` for another moderated subreddit.

- **Backup to wiki** writes the current extension settings to that wiki page.
- **Restore from wiki** loads settings into the editor. Click **Save settings** afterward to apply them.


See also: [[Configuration]], [[Queues Box]], [[Pill Buttons]], [[Features]]