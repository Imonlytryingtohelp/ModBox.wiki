# Other Features

This page covers additional ModBox features not covered in detail elsewhere.

## Profile View

View a user's recent posts and comments without leaving Reddit. Useful for checking user history before taking moderation action.

### Accessing Profile View

1. Click the `P` button on a post or comment.
3. The profile view opens in an overlay

### What's Displayed

- **Recent Comments** - User's most recent comments with links to context
- **Recent Posts** - User's submissions
- **User Info** - Account age, karma, suspended status (if visible)
- **Moderated Subreddits** - List of subreddits the user moderates (if public)

### Sorting and Filtering

- **Sort** - New, Top, Hot, Controversial
- **Listing** - Comments, Posts, or Overview (all)
- **Time Range** - Last hour, day, week, month, year, all time (depending on sort)

Click any post or comment to navigate to it directly.

### Closing Profile View

- Click the X button in the overlay
- Or click outside the profile view
- The view closes and you remain on your current page

## Link Generator

Create shareable ban action links that trigger moderation actions when clicked. Useful for coordinating bans across multiple moderators or creating ban action templates.

### What are ModBox Links?

ModBox links are specially formatted URLs (modbox://) that contain information for moderation actions:

- User to ban
- Subreddit (optional)
- Ban reason
- Ban note

When clicked in Reddit, they trigger ModBox to perform the action.

### Generating a Ban Link

1. Access the Link Generator through ModBox settings or Context Popup (Ban User option)
2. Fill in:
   - **Username** - User to ban
   - **Reason** - Ban reason (optional)
   - **Note** - Ban note to add (optional)
   - **Subreddit** - Target subreddit (optional; uses current if blank)
3. Click "Generate"
4. The link appears in a field and is copied to your clipboard

### Using a Ban Link

1. You have the link in your clipboard
2. Paste it (Ctrl+V) into Reddit chat, modmail, or external communication
3. Share with other moderators
4. When someone clicks the link, ModBox processes the ban action

### Customizing Ban Links

- Include a custom ban reason and note
- Leave reason blank for a standard ban
- Include subreddit or let it default to current subreddit
- Share links across platforms or applications

### Limits

- Links only work for moderators of the target subreddit
- Requires ModBox extension to be installed
- Clicking opens Reddit and triggers the action

## Theme Support

ModBox respects your system's dark/light theme preference and provides manual override.

### System Theme

ModBox automatically detects:

- Windows dark mode
- macOS dark mode
- Linux dark mode (via browser settings)

The UI adapts automatically.

### Manual Theme Override

1. Open ModBox settings from the toolbar
2. Find "Theme Mode"
3. Select:
   - **System** - Use browser/OS setting
   - **Light** - Force light theme
   - **Dark** - Force dark theme
4. ModBox updates immediately

### Theme Customization

ModBox themes are built-in and match Reddit's default styles. Custom CSS is not currently supported.

## Update Checker

ModBox automatically checks for new versions and notifies you when updates are available.

### How It Works

- Checks for updates periodically in the background
- Notifies you through the Queues Box
- Shows changelog information
- Does not auto-install updates

### Manual Update Check

1. Click the ModBox info icon in Queues Box
2. Select "Check for Updates"
3. ModBox checks and displays the result
4. If an update is available, instructions appear


## Removal Config Caching

ModBox caches your removal configuration for performance:

- First load fetches from wiki
- Subsequent loads use cached version
- Cache expires after a time period
- Changes made in the GUI immediately update cache

### Clearing Cache

If removal reasons don't update:

1. Reload the page (Ctrl+R)
2. Cache clears and fresh config is loaded
3. Or wait for cache expiration

### Manual Cache Management

Currently, cache is managed automatically. Force refresh by reloading the page.

## Browser Storage

ModBox uses your browser's local storage to save:

- Personal settings (theme, position preferences)
- Cache of wiki configurations
- Queue bar state

### Clearing Data

1. Open browser Settings
2. Find Clear Browsing Data / Cache
3. Select "Cookies and other site data"
4. Clear data for reddit.com domains
5. ModBox will reload defaults on next use

Warning: This will also clear your Reddit session if not careful.

## Old Reddit vs New Reddit

ModBox supports both Reddit interfaces:

- **New Reddit** (reddit.com) - Partial support
- **Old Reddit** (old.reddit.com) - Full support

Some UI elements may appear different between versions, but functionality is equivalent.

### Queue Bar on Old Reddit

If the Queue Bar doesn't appear on Old Reddit:

1. Reload the page
2. Try accessing a moderated subreddit modqueue directly

## Modmail Support (In Development)

Modmail integration is currently under development. Current status:

- Modmail count display in Queue Bar (works)
- Full modmail conversation viewing (in progress)
- Modmail reply functionality (planned)
- Full feature available in upcoming version

## Performance Tips

- Disable unused features to improve performance
- Use old Reddit if experiencing slowness on new Reddit
- Check browser console for error messages
- Clear cache if ModBox seems buggy

