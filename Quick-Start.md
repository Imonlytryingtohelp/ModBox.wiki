# Quick Start

This page covers the fastest way to get ModBox working on Reddit and complete your first moderation actions.

## 1. Install the extension

Follow the installation steps in [README](../README.md), or use the latest release package for your browser.

Typical installation flow:

1. Download the latest release archive.
2. Extract it to a folder.
3. Open your browser's extension page.
4. Enable Developer Mode.
5. Load the unpacked extension from the extracted folder.

## 2. Confirm it is active

Open a moderated subreddit and look for ModBox UI elements such as:

- `MOD ACTIONS` buttons on posts and comments
- a queue bar on modqueue-related pages
- inline action pills next to usernames

If nothing appears, reload the page and confirm that the subreddit is one where you are a moderator.

## 3. Configure removal reasons

Before you start removing content regularly, open the ModBox settings modal from the queue box and go to the Removal Reasons tab.

From there you can:

- add or remove removal reasons
- reorder the reasons shown to moderators
- set default notes or note types for each reason
- configure flair, reply, or lock behavior for specific entries

See [[Removal Reasons]] for a more detailed explanation.

## 4. Configure note types

ModBox also supports note types for usernotes. In the settings UI, open the Note Types section to create or manage the note categories your moderators use.

Common examples include:

- spam
- warning
- high profile
- no action

This gives your moderation workflow a more consistent note structure and makes shared notes easier to understand later.

## 5. Use the moderation overlay

1. Navigate to a post or comment you can moderate.
2. Click the `MOD ACTIONS` control.
3. Select the relevant tab:
   - Post / Comment Actions
   - Quick Actions
   - Playbooks
   - User Actions
4. Choose the action you need.
5. Confirm the action or apply a reason.

Common actions include:

- Approve items
- Remove with a reason
- Spam items
- Ban or unban a user
- Apply or edit flair
- Add a usernote while acting

## 6. Use a quick action or playbook

If your subreddit has wiki-configured quick actions or playbooks, you can run them from the overlay instead of repeating a multi-step process.

Use playbooks for tasks like:

- remove + ban + note
- approve with a follow-up comment
- user restriction or modmail workflow
- custom multi-step moderation flows

## 7. Review queue items in bulk

Visit the relevant moderation queue or mod listing page and look for the ModBox queue bar.

Bulk actions may include:

- selecting multiple queue items
- filtering or searching within the list
- approving, removing, or spamming many items together
- checking recent modlog entries on items

## 8. Inspect user history and notes

Click the inline pills next to usernames to access tools such as:

- `N` for notes
- `H` for history
- `P` for profile
- `ML` for modlog

These tools are useful when evaluating ban decisions, suspicious posting patterns, or user appeals.


---

See also: [[Features]], [[Configuration]], [[Troubleshooting]]
