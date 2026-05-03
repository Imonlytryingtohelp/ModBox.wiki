# Canned Replies

Canned Replies are pre-written response templates that you can quickly copy and paste into modmail, removal messages, or comments. Useful for frequently-used responses to subreddit questions. These are stored and configured per moderator. 

## Overview

Replies are stored in a wiki page that all moderators can access.

## Setting Up Canned Replies

### Initial Configuration

1. Go to a subreddit you moderate and have access to.
2. Open the Queue Bar (if visible)
3. Look for a "Canned Replies" button or access the feature through ModBox settings
4. ModBox will automatically create the `modbox/cannedreplies` wiki page if needed

### Adding Canned Replies Through the GUI

1. Access the Canned Replies editor (through Queue Bar or settings)
2. Click "Add Reply"
3. Enter:
   - **Name** - Short identifier (appears in the menu)
   - **Text** - The full response text
4. Click "Save"
5. The reply is saved to your wiki page


## Using Canned Replies

### Copying a Reply

1. Open the Canned Replies selector (through Queue Box)
2. Find the reply you want to use
3. Click the reply
4. The text is copied to your clipboard
5. Paste it (Ctrl+V) into your modmail or comment


## Managing Canned Replies

### Editing a Reply

1. Access the Canned Replies editor
2. Find the reply to edit
4. Modify the name or text
5. Click "Save"

### Deleting a Reply

1. Access the Canned Replies editor
2. Find the reply to delete
3. Click the delete button (trash icon)
4. Confirm deletion
5. The reply is removed from the list


## Wiki Page Configuration

Advanced moderators can manually edit the `modbox/cannedreplies` wiki page:

1. Go to your subreddit wiki settings
2. Find the `modbox/cannedreplies` page
3. Edit the raw content directly

The format is:

```
{
  "schema": "ModBox/canned-replies/v1",
  "replies": [
    {
      "name": "Reply Name",
      "text": "Reply content here"
    }
  ]
}
```

Or as markdown with custom format - see ModBox documentation for schema details.

## Accessing Canned Replies from Queue Box


1. Look for a "Canned Replies" button or icon
2. Click it to open the replies list
3. Copy the reply you want
4. Navigate to where you want to paste it
5. Paste (Ctrl+V)


## Troubleshooting Canned Replies

### Replies not appearing

- Check that the `cannedreplies` wiki page exists
- Reload the page
- Verify you have permission to view/edit the page
- Check the wiki page is in the correct JSON format

### Can't add new replies

- Verify you have edit permission for the wiki page
- Try using the GUI editor instead of manual wiki editing
- Check that the page is not locked by another admin



For more help, see [FAQ and Troubleshooting](FAQ-Troubleshooting.md).

