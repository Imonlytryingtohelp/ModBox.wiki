# FAQ and Troubleshooting

Common questions and solutions for ModBox issues.

## Frequently Asked Questions

### Q: Does ModBox work on my browser?

A: ModBox is officially supported on:

- Chrome/Chromium version 88 and above

Other browsers (Safari, Edge, Opera) are not officially supported, though some may work.

### Q: Will ModBox work on mobile?

A: ModBox is designed for desktop browsers and may not work properly on mobile devices. Use a desktop browser for full functionality.

### Q: Is my data safe? What does ModBox access?

A: ModBox:

- Runs locally in your browser
- Never sends data outside of Reddit
- Accesses only the data it needs for functionality
- Stores personal settings in your browser storage
- Can only access Reddit domains you visit
- Requires permission to access Reddit cookies for authentication

ModBox does not:

- Collect analytics
- Send data to external servers
- Track your behavior
- Sell or share data
- Access your password

For full details, check the extension permissions.

### Q: Can I use ModBox on multiple subreddits?

A: Yes. ModBox works on any subreddit you moderate. Each subreddit can have its own configuration stored in wiki pages.

### Q: Can multiple moderators use the same configuration?

A: Yes. All moderators can access the shared wiki pages containing:

- Removal reasons
- Quick actions
- Usernotes

Each moderator's personal settings (theme, position preferences, canned replies) are mod-specific.

### Q: How do I share settings between my subreddits?

A: 

1. Copy the configuration from the source subreddit's wiki page
2. Paste it into the target subreddit's wiki page
3. Both subreddits now have the same configuration

You can also manually edit the JSON to customize per-subreddit.

### Q: Can I use ModBox on old Reddit and new Reddit?

A: Yes, ModBox works on both:

- reddit.com/sh.reddit.com (new Reddit)
- old.reddit.com (old Reddit)

Configuration and settings work across both versions.

### Q: How do I update ModBox?

A: Updates install automatically through your browser's extension system:

1. Your browser checks for updates periodically
2. When available, the update installs in the background
3. You may need to reload Reddit to see new features
4. Or manually update through your browser's extension settings


### Q: Where are my settings stored?

A: ModBox stores data in two places:

- **Browser Storage** - Your personal preferences (theme, position, etc.)
- **Subreddit Wiki** - Shared configuration (removal reasons, canned replies)

Browser storage is device-specific. Wiki storage is shared with other moderators.

### Q: Can I backup my configuration?

A: Yes:

1. Go to your subreddit's wiki
2. View the `modbox/removalreasons`, `modbox/cannedreplies`, etc. pages
3. Copy the full page content
4. Save to a text file or document
5. Can restore by pasting back into wiki

## Troubleshooting

### ModBox doesn't appear on Reddit

**Solution:**

1. Verify the extension is installed in your browser
2. Check that ModBox is enabled (not disabled in extension settings)
3. Reload the Reddit page (Ctrl+R)
4. Try accessing a moderated subreddit
5. Check browser console for errors (F12 > Console)

### ModBox buttons not showing

**Solution:**

1. Check that you're in a moderated subreddit
2. Reload the page
3. Verify you have the necessary permissions
4. Try accessing a different part of the page (post vs comment)

If a specific button doesn't show:

1. Check if that feature is enabled in ModBox settings
2. Verify the required wiki page exists
3. Try reloading the page

### Removal reasons not appearing

**Solution:**

1. Verify the `modbox/removalreasons` wiki page exists
2. Check that the page is not empty
3. Reload the Reddit page
4. Check that you have permission to edit the wiki page
5. Verify the page content is valid JSON or proper format

### Queue Bar not working

**Solution:**

1. Check that Queue Bar is enabled in settings
2. Verify you're in a moderated subreddit
3. Reload the page
4. Check for "Queue Bar Enabled" toggle

If counts are incorrect:

1. Reload the page to refresh counts
2. The counts are a snapshot; Reddit updates them asynchronously
3. Try accessing the actual queue on Reddit to compare

### Bulk actions not working

**Solution:**

1. Ensure you have permission to perform the action
2. Try selecting fewer items
3. Reload the page and try again
4. Check browser console for error messages

### Usernotes not appearing

**Solution:**

1. Verify you have permission to view usernotes
2. Check that Toolbox configuration exists (if using Toolbox notes)
3. Reload the page
4. Try on a different user

### Performance issues / slowness

**Solution:**

1. Try disabling Queue Bar auto-refresh
2. Reduce the polling frequency
3. Disable unused ModBox features
4. Check for browser extensions that might conflict
5. Try using old Reddit instead of new Reddit
6. Clear browser cache

### Extension works on new Reddit but not old Reddit

**Solution:**

1. Reload the old Reddit page
2. Check that ModBox is enabled in settings
3. Try accessing a modqueue directly
4. Check browser console for errors

### Changes not saving

**Solution:**

1. Check that you have edit permission for the wiki page
2. Reload the page to see if changes were actually saved
3. Try making the change again
4. Check browser storage isn't full

### Context popup doesn't appear

**Solution:**

1. Right-click directly on a post or comment
2. Not on whitespace or other page elements
3. Reload the page
4. Check that Context Popup is enabled in settings

### Links from ban generator don't work

**Solution:**

1. Ensure ModBox is installed in the browser receiving the link
2. User must be logged into Reddit
3. User must be a moderator of the target subreddit
4. Links are browser/user specific

## Advanced Troubleshooting

### Checking the Browser Console

Error messages can help diagnose issues:

1. Press F12 to open Developer Tools
2. Click the Console tab
3. Look for messages starting with "[ModBox]"
4. Red error messages indicate problems
5. Take note of the error message
6. Check the troubleshooting section above

### Reporting Issues

If you've tried the above solutions:

1. Document what you were doing when the issue occurred
2. Note your browser type and version
3. Note ModBox version (shown in About page)
4. Check the browser console for error messages
5. Contact the ModBox developer with this information

### Resetting ModBox

To reset ModBox to default settings:

1. Open browser Extension Settings
2. Find ModBox
3. Click "Remove" or "Uninstall"
4. Reload Reddit to confirm removal
5. Reinstall ModBox from the extension store
6. Reload Reddit

Note: This will clear all browser settings but not wiki configurations.

## Common Error Messages

### "Unable to read Reddit csrf_token cookie"

This error occurs when ModBox can't authenticate with Reddit.

**Solution:**

1. Ensure you're logged into Reddit
2. Clear Reddit cookies and re-login
3. Disable browser VPN/proxy temporarily
4. Check Reddit's status (may be down)

### "Failed OAuth token exchange"

ModBox cannot authenticate with Reddit.

**Solution:**

1. Log out and log back into Reddit
2. Reload the page
3. Check Reddit's status
4. Verify you're on the correct Reddit domain

### "Permission denied"

You don't have permission to perform the action.

**Solution:**

1. Verify you're a moderator of the subreddit
2. Check your moderator permissions (you may be restricted from certain actions)
3. Try the action in a subreddit where you have full permissions

### "Wiki page not found"

ModBox cannot find the required configuration page.

**Solution:**

1. Check that the wiki page exists
2. Verify the page name is spelled correctly
3. Try creating the page manually if it doesn't exist
4. Check page permissions (should be "All revisions")

## Getting More Help

If you've worked through this troubleshooting guide and still need help:

1. Check the feature-specific pages (Removal Reasons, Queue Bar, etc.) for more detailed help
2. Review the Getting Started guide for setup issues
3. Document your issue with:
   - What you were trying to do
   - What happened instead
   - Browser and ModBox version
   - Any error messages from the console
4. Contact the ModBox developer with this information

