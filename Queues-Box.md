# ModBox Queues Box

The ModBox Queues Box is the floating moderation control panel that stays available while you work in Reddit. It provides queue navigation, unread-work indicators, layout controls, and access to ModBox settings.

## What the Queues Box does

### Queue navigation

The box provides quick access to the moderation queues supported by ModBox, including:

- modqueue
- unmoderated content
- reported content
- modmail

The exact queues shown can depend on the current subreddit and the permissions available to your moderator account.

### Queue counts

Queue buttons display the number of items currently available when Reddit provides a count. Counts refresh in the background while the box is active. Large counts are shortened to `999+`; a count of `?` means that ModBox could not read a usable count from Reddit.

Unread modmail work can also be represented by the modmail count when Reddit returns the relevant unread categories.

### Collapse and expand

Collapse the box when you need more room on the page. The collapsed state is remembered by ModBox and is restored on later page loads.

### Move the box

The Queues Box can be dragged by its header or drag area. ModBox keeps it inside the browser window while it is moved. Double-click the header to return it to the configured position.

The default position is the bottom-right corner. The position can be changed in ModBox settings.

### Settings access

Open the gear icon in the Queues Box to access ModBox settings:

- Removal reasons
- Quick actions
- Playbooks
- Extension settings

### About page

Shows information about your version, and the latest available version. 

## Troubleshooting

- **The box is not visible:** Confirm ModBox is enabled and that you are on a subreddit or reddit page supported by the extension.
- **A queue is missing:** Check that you are viewing the correct subreddit and that your Reddit account has the required moderator permission.
- **Counts show `?`:** Reddit did not return a usable count; the queue may still be usable.
- **The box blocks page content:** Drag it to another location, change its configured position, or collapse it.

---

See also: [[Features]], [[Using ModBox]], [[Configuration]], [[Settings GUI]], [[Pill Buttons]]