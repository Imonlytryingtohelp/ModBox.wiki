# Queue Box

The Queue Box is a persistent toolbar that displays your moderation queue counts and provides quick access to bulk moderation tools.

## Overview

The Queue Box shows:

- **Unmoderated Count** - Posts and comments awaiting review
- **Reported Count** - Items reported by users
- **Modqueue Count** - Items removed by AutoModerator, reddit, or flagged for manual review
- **Modmail Count** - Unread modmail conversations

Each count is a clickable link that takes you directly to that queue.


## Queue Box Position and Appearance

The Queue Box can be positioned on the right or left of the page:

### Moving the Queue Box

- Open Settings > Extension Settins
- Change "Queue box position"
- Click "save settings"

### Collapsing the Queue Box

- Click the collapse button (downward arrow) to minimize the Queue Box
- Counts remain visible; full queue links are hidden
- Click again to expand

## Queue Box Scope

The Queue Box can display counts for:

- **Current Subreddit** - Only the subreddit you're currently viewing
- **Configured Subreddit** - A fixed subreddit of your choice
- **All Moderated Subreddits** - Combined counts across all subreddits you moderate

To set the scope:

1. Open ModBox settings
2. Find "Queue Box Scope"
3. Select the desired option
4. If "Configured Subreddit" is chosen, enter the subreddit name
5. Reload the page

## Queue Links

By default, Queue Box links use your current view mode (new Reddit or old Reddit). To change this:

1. Open ModBox settings
2. Set "Queue Box Link Host":
   - **Extension Preference** - Uses ModBox's configured default
   - **New Reddit** - Always link to new.reddit.com
   - **Old Reddit** - Always link to old.reddit.com
3. Optionally check "Open in New Tab" to open queue links in a new tab instead of the current one

## Bulk Queue Tools

When viewing a moderation queue on old reddit, ModBox adds a toolbar with bulk action capabilities:

### Selecting Items

- Click checkboxes next to queue items to select them
- Use "Select All" to select all visible items on the page
- Use "Deselect All" to clear selections
- Use the search bar to filter items, then select filtered results

### Bulk Actions

Once items are selected:

- **Approve** - Approve all selected items at once
- **Remove** - Remove all selected items (opens reason selector)
- **Spam** - Mark all selected items as spam


### Filtering Queue Items

The search bar in the bulk tools allows you to filter items by:

- Author name
- Part of the post/comment text
- Subreddit
- Type (post or comment)

Filter results are highlighted. Select filtered items and perform bulk actions.

## Polling and Auto-Refresh

The Queue Box periodically checks for queue updates:

- Checks every 30 seconds by default
- Counts update automatically without page reload
- When a count increases, it briefly highlights to draw attention

## Modmail Integration

The Queue Box displays unread modmail count. Click it to view modmail conversations.

Note: Full modmail functionality is currently under development.

## Performance Considerations

Checking queue counts requires API calls. If you experience slowness:

- Increase the polling interval in settings (check less frequently)
- Disable auto-refresh and check manually
- Reduce the number of subreddits if using "All Moderated" scope

## Troubleshooting Queue Box

### Queue Box not showing

- Check that extension is active in chrome
- Reload the page
- Ensure you're logged into Reddit

### Counts seem incorrect

- Reload the page to refresh counts
- The displayed count is a snapshot; Reddit may update the actual queue asynchronously
- Try accessing the queue directly on Reddit to verify the count


For more help, see [FAQ and Troubleshooting](FAQ-Troubleshooting.md).

