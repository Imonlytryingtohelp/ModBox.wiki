# Usernotes

ModBox integrates with Toolbox usernotes, allowing you to view and add notes about users directly from the extension. ModBox also supports Reddit's native modnotes system with automatic deduplication.

## Overview

Usernotes (also called user notes or modnotes) are notes about users that moderators can reference during moderation decisions. They track:

- Rule violations
- Warnings
- Ban information
- Other relevant history

ModBox supports two systems:

- **Toolbox Notes** - Wiki-based notes stored in your subreddit's wiki
- **Reddit Modnotes** - Native Reddit modnotes built into the moderation interface

## Viewing Usernotes

### From Context Popup

1. Right-click a post or comment
2. Select "Usernotes" from the menu
3. The usernotes viewer opens showing all notes for that user

### From Profile View

1. Open a user's profile (through Context Popup or other means)
2. Look for the usernotes section
3. Click to view or add notes

## Adding a Usernote

### Quick Add

1. Open the usernotes viewer for a user
2. Click "Add Note"
3. Enter the note text (the reason or warning)
4. Select the note type (if using Toolbox notes)
5. Click "Save"
6. The note is added to the user's record

### Note Types (Toolbox)

If using Toolbox usernotes, you can categorize notes by type:

- Ban
- Warning
- Removal
- Suspended
- Shadowban
- Muted
- Flair
- Good Contributor
- No action

Choose the appropriate type when adding a note. The type is color-coded in the viewer.

### Adding Notes with Removal

When you remove a user's post or comment, you can automatically add a usernote:

1. Use the removal reason button or context menu
2. Optionally set a usernote message in the removal configuration
3. When removal is confirmed, the usernote is added automatically

## Viewing User Note History

The usernotes viewer shows:

- **Note Text** - What the note says
- **Type** - The category of note (Toolbox only)
- **Added By** - Which moderator added the note
- **Date** - When the note was added
- **Warnings** - If the user has multiple warnings or bans, they're highlighted

Click on any note to view full details.

## Deduplication

If you use both Toolbox notes and Reddit modnotes:

- ModBox automatically deduplicates similar notes
- Duplicate notes (added within 60 seconds with similar text) are marked as duplicates
- You only see one copy of each note

To disable deduplication or adjust the time window:

1. Open ModBox settings
2. Find "Usernotes Deduplication"
3. Adjust as needed

## Editing and Deleting Usernotes

### Editing a Note

1. Open the usernotes viewer
2. Find the note to edit
3. Click the edit button (pencil icon)
4. Modify the note text or type
5. Click "Save"

Note: Editing is only available for notes you added. Notes from other moderators cannot be edited.

### Deleting a Note

1. Open the usernotes viewer
2. Find the note to delete
3. Click the delete button (trash icon)
4. Confirm deletion
5. The note is removed from the user's record

Note: You can only delete notes you added.

## Setting Up Toolbox Notes

If you want to use Toolbox notes in ModBox:

1. Ensure your subreddit has a Toolbox configuration
2. ModBox will automatically detect it
3. Create a wiki page called "toolbox" in your subreddit
4. Follow Toolbox documentation for the schema

ModBox reads Toolbox configurations from the "toolbox" wiki page and displays notes accordingly.

## Setting Up Reddit Modnotes

Reddit modnotes are built into the moderation interface:

1. No setup required - they work automatically
2. Use Reddit's native note-adding interface or ModBox's interface
3. ModBox will display them in the usernotes viewer

## Modnote Colors and Types

Reddit modnotes use color coding and types:

- Red - Ban related
- Orange - Warning
- Green - Approval or good behavior
- Blue - General note
- Yellow - Other note type

The type and color are automatically set when you create the note.

## Performance Considerations

Fetching usernotes for a user requires API calls:

- First time loading notes may take a moment
- Notes are cached for the session
- Cache is cleared when you reload the page

## Troubleshooting Usernotes

### Usernotes don't appear

- Check that you have permission to view usernotes in the subreddit
- Ensure the subreddit is set up with either Toolbox notes or Reddit modnotes
- Reload the page
- Check the browser console for error messages

### Can't add notes

- Verify you have permission to add usernotes
- Check that you're in a subreddit you moderate
- Try refreshing the page

### Notes from other moderators don't show

- Notes are cached; reload the page to refresh
- Some notes may have different visibility settings
- Check subreddit permissions

### Deduplication is removing notes I need

- Adjust deduplication settings (or disable it) in ModBox settings
- Or manually edit notes to make them unique
- Reload the page after changing settings

For more help, see [FAQ and Troubleshooting](FAQ-Troubleshooting.md).

