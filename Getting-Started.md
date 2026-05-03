# Getting Started with ModBox

## Installation

### For Chrome/Chromium

1. Download the ModBox extension zip file from the release page.
2. Extract (unzip) the file to a folder on your computer
3. Open Chrome and go to `chrome://extensions/`
4. Enable "Developer mode" using the toggle in the top-right corner
5. Click "Load unpacked"
6. Navigate to the extracted ModBox folder and select it
7. The ModBox extension will appear in your extensions list
8. The ModBox icon will appear in your extension toolbar

## Initial Setup

After installation, ModBox works immediately on Reddit pages. However, to use advanced features like custom removal reasons and canned replies, you need to configure your subreddit's wiki pages.

### What Permissions Does ModBox Need?

ModBox requires permission to access Reddit domains to:

- Read removal reasons and configurations from your subreddit wiki
- Save settings and preferences to your browser storage
- Perform moderation actions on queue items, comments, and posts
- Access modmail conversations (when implemented)

ModBox never sends data outside of Reddit. All processing happens locally in your browser.

## Basic Configuration

ModBox requires wiki pages to store its configurations. These are separate from Reddit's built-in wiki and use the ModBox naming convention.

### Creating Your Basic Wiki Pages

1. Go to your subreddit's wiki settings: `old.reddit.com/r/YOUR_SUBREDDIT/wiki/pages`
2. You'll see a list of existing wiki pages
3. To add a new ModBox configuration page:
   - Browse to one of the following:
     - `old.reddit.com/r/YOUR_SUBREDDIT/wiki/modbox/removalreasons` (for removal templates)
     - `old.reddit.com/r/YOUR_SUBREDDIT/wiki/modbox/quickactions` (for quick action buttons)
     - `old.reddit.com/r/YOUR_SUBREDDIT/wiki/modbox/playbooks` (for action workflows)
     - `old.reddit.com/r/YOUR_SUBREDDIT/wiki/modbox/cannedreplies` (for response templates)
4. Click "Create page..." on each page and then click save.      
5. Click "Settings" on each page then set and save the following option:
   - who can edit this page?: "only mods may edit and view"
   - Include in wiki: Leave unchecked (this is just for ModBox)

5. Leave the page empty for now. ModBox provides a GUI editor for these pages.

### Editing Configurations Through ModBox GUI

Rather than manually editing wiki pages, you can use ModBox's built-in GUI:

1. Navigate to your subreddit
2. Look for ModBox elements in the moderation interface (removal buttons, queue bar, etc.)
3. Find the settings or edit buttons within these elements
4. Modify your configuration through the interactive editor
5. Click `save` to save the changes to your wiki page

This approach is easier and prevents syntax errors.


## Settings and Preferences

ModBox stores your personal preferences in browser storage:

- ModBox Queue box position.
- Theme preference (light/dark).
- Which features are enabled.
- Default send modes for removal reasons.
- Context popup position.

These settings are local to your browser and don't sync across devices.

## Checking for Updates

ModBox periodically checks for updates. When a new version is available:

1. ModBOx Queues box will turn orange and display "Update available!"
2. Open About page and click "Check for Update" to manually check
3. The notification includes changelog information
4. Install the update through your browser's extension management page

## Next Steps

Now that you've installed and configured ModBox, explore:

- [Features Overview](Features.md) to see what ModBox can do
- [Removal Reasons](Removal-Reasons.md) to set up your first removal templates
- [Queue Bar](Queue-Bar.md) to learn about queue navigation
