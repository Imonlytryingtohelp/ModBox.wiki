# Comment Nuke

Comment Nuke is a bulk removal tool for entire comment threads. Remove a parent comment and all its replies in a single action with optional usernotes and modmail.

## Overview

Comment Nuke is useful when:

- You need to remove a problematic comment and all discussion stemming from it
- A user has posted multiple rule-breaking comments in a thread
- You want to clean up a derailed comment thread

The tool provides:

- Comment and reply counting
- Confirmation before removal
- Usernote support
- Selective removal (skip distinguished comments if desired)

## Enabling/Disabling Comment Nuke

By default, Comment Nuke is enabled and adds an "R" button to all comments when you hover over them. To toggle it:

1. Open ModBox settings
2. Find "Comment Nuke Button Enabled"
3. Toggle on or off
4. Save the settings
5. Reload the page

## Using Comment Nuke

### Removing a Comment Thread

1. Navigate to any post with comments
2. Click "R" (Remove) button next to a comment. 
4. A confirmation dialog appears showing:
   - How many comments will be removed
   - The number of distinguished comments that might be skipped
   - Any partially-loaded replies that may remain
5. Click "Remove" to confirm, or "Cancel" to abort
6. The comment and its replies are removed

### Understanding the Confirmation Dialog

The confirmation shows important information:

- **Comments to Remove** - Total count of the parent comment and all visible replies
- **Distinguished Comments** - Count of moderator/admin comments that might be skipped (see options below)
- **Omitted Replies** - Replies that couldn't be loaded (may remain if you proceed)

### Distinguished Comments Option

By default, Comment Nuke skips distinguished comments (moderator stickied messages, AutoModerator notes). To change this:

1. Open ModBox settings
2. Find "Comment Nuke - Ignore Distinguished Comments"
3. Uncheck to include distinguished comments in removals
4. This setting takes effect on the next removal


## Partial Comment Trees

Comment Nuke only removes comments that are currently loaded on the page. If Reddit hasn't fully expanded a comment tree:

- Collapsed "show more replies" sections may not be expanded
- The confirmation dialog warns about "omitted replies"
- You can manually expand all replies before using Comment Nuke to ensure full removal

To expand all replies:

1. Click the "Load more replies" or "Continue thread" link at the bottom of comment chains
2. Wait for Reddit to load additional comments
3. Then use Comment Nuke

## Performance Considerations

Removing many comments at once may cause brief page slowness. If you experience issues:

- Try removing fewer comments at once
- Ensure all comments are fully loaded before removing
- Check your browser's developer console for error messages

## Troubleshooting Comment Nuke

### The "R" button doesn't appear

- Check that Comment Nuke is enabled in settings
- Reload the page
- Ensure you have permission to remove comments in the subreddit

### Removal fails or errors appear

- Check that you have comment removal permissions
- Try refreshing the page and trying again
- Check the browser console for error messages

### Not all replies were removed

- Some replies were not fully loaded on the page
- Try manually expanding all replies before using Comment Nuke
- See "Partial Comment Trees" section above

### Distinguished comments weren't removed

- Distinguished comments are protected by default
- Change the setting described in "Distinguished Comments Option" above
- Reload the page and try again

For more help, see [FAQ and Troubleshooting](FAQ-Troubleshooting.md).

