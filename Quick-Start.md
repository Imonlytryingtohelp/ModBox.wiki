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

## 3. Use the moderation overlay

1. Navigate to a post or comment you can moderate.
2. Click the `MOD ACTIONS` control.
3. Select the relevant tab:
   - Post / Comment Actions
   - User Actions
   - Quick Actions
   - Playbooks
   - Settings
4. Choose the action you need.
5. Confirm the action or apply a reason.

Common actions include:

- Approve items
- Remove with a reason
- Spam items
- Ban or unban a user
- Apply or edit flair
- Add a usernote while acting

## 4. Use a quick action or playbook

If your subreddit has wiki-configured quick actions or playbooks, you can run them from the overlay instead of repeating a multi-step process.

Use playbooks for tasks like:

- remove + ban + note
- approve with a follow-up comment
- user restriction or modmail workflow
- custom multi-step moderation flows

## 5. Review queue items in bulk

Visit the relevant moderation queue or mod listing page and look for the ModBox queue bar.

Bulk actions may include:

- selecting multiple queue items
- filtering or searching within the list
- approving, removing, or spamming many items together
- checking recent modlog entries on items

## 6. Inspect user history and notes

Click the inline pills next to usernames to access tools such as:

- `N` for notes
- `H` for history
- `P` for profile
- `ML` for modlog

These tools are useful when evaluating ban decisions, suspicious posting patterns, or user appeals.

## 7. Customize it for your subreddit

If your subreddit has wiki pages set up, ModBox can load:

- removal reasons
- quick actions
- playbooks
- canned replies
- extension settings

This is optional. ModBox still works with built-in defaults when these pages are missing.

## Recommended first workflow

For new moderators, the best first steps are:

1. Open a comment and test the `MOD ACTIONS` panel
2. Remove an item with a reason and a usernote
3. Open a username’s `H` or `N` panel
4. Try the queue bar on a modqueue page
5. Add a custom removal reason page if your mod team wants structured removal categories

---

See also: [[Features]], [[Configuration]], [[Troubleshooting]]
