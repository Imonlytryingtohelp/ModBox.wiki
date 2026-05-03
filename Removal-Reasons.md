# Removal Reasons

Removal reasons are customizable templates that moderators can apply when removing posts and comments. ModBox lets you configure these directly through an easy-to-use GUI.

## Overview

A removal reason includes:

- **Title** - Short name displayed in the removal button
- **Body** - Full text sent to the user
- **Applies To** - Posts, comments, or both
- **Send Mode** - How the reason is delivered (reply, PM, both, or silent)
- **Send as Stickied** - If replying, whether the message is stickied (posts only)
- **Add Usernote** - Optional note added to user's Toolbox usernotes
- **Remove AutoModerator Note** - Automatically remove AM's removal reason before sending

## Setting Up Removal Reasons

### Initial Configuration

1. Navigate to your subreddit
2. Click the ModBox removal reason button or access the configuration editor
3. ModBox will automatically create the required wiki page (`modbox/removalreasons`) if it doesn't exist
4. You'll see the removal reason editor interface

### Adding a New Removal Reason

1. In the removal reason editor, click "Add Reason" or the plus button
2. Fill in the form:
   - **Name**: A short identifier (appears on the removal button)
   - **Body**: The full text users will receive
   - **Applies To**: Select "Posts", "Comments", or "Both"
   - **Send Mode**: 
     - Reply: Comment reply on the removed content
     - PM: Private message to the user
     - Both: Send both reply and PM
     - None: Silent removal (no message to user)
   - **Stickied** (if applicable): Check to make the reply sticky
   - **Usernote** (optional): Text to add to the user's Toolbox notes
3. Click "Save" to add the reason

### Editing an Existing Removal Reason

1. Find the reason in the editor list
2. Click the edit button (pencil icon)
3. Modify the fields as needed
4. Click "Save"

### Deleting a Removal Reason

1. Find the reason in the editor list
2. Click the delete button (trash icon)
3. Confirm deletion

## Using Removal Reasons

### Removing a Post or Comment

1. Navigate to the post or comment you want to remove
2. Click the removal reason button (usually labeled "R" or "Remove")
3. Select the removal reason from the list
4. Review the message that will be sent
5. Click "Remove" to apply
6. The content is removed and the message is sent to the user

### Modifying the Message Before Sending

Many removal buttons allow you to edit the message before sending:

1. After selecting a reason, the editor opens
2. Edit the message text as needed
3. Change the send mode if desired
4. Click "Confirm" to proceed with the modified message

## Advanced: Quick Actions

Quick actions are buttons that perform multiple actions at once:

- Remove the content
- Add a usernote
- Apply multiple reasons in sequence

To set up quick actions, see [Playbooks](Removal-Reasons.md#playbooks) or the Quick Actions page.

## Advanced: Playbooks

Playbooks are workflows that chain multiple moderation actions:

1. Remove with a specific reason
2. Ban the user with a note
3. Add multiple usernotes
4. Send multiple modmails

### Creating a Playbook

1. Open the removal reason editor
2. Find the "Playbooks" section
3. Click "Add Playbook"
4. Define the name and sequence of actions
5. Set the order and conditions for each action
6. Save the playbook

### Using a Playbook

Once created, playbooks appear as buttons in your moderation interface. Click them to execute the entire workflow at once.

## Variables in Removal Reasons

ModBox supports variables in removal reason text that are replaced with actual values:

- `{kind}` - The type of content (post or comment)
- `{author}` - The user who created the content
- `{subreddit}` - Your subreddit name
- `{title}` - The post title (only for posts)

Example: "Your {kind} in r/{subreddit} was removed for rule 3."

## Default Send Mode

Set a default send mode that's used when you don't explicitly choose:

1. Open the removal reason editor
2. Find the settings area
3. Set "Default Send Mode" to Reply, PM, Both, or None
4. This preference is saved to your browser

## Troubleshooting Removal Reasons

### Removal buttons not appearing

- Check that your `modbox/removalreasons` wiki page exists
- Ensure you have permission to edit this page
- Reload the page to refresh ModBox

### Message not being sent

- Check the "Send Mode" setting for that reason
- Ensure you haven't selected "None" as the send mode
- Verify you have permission to send modmail/replies in the subreddit

### Variables not being replaced

- Ensure you're using the exact variable names: {kind}, {author}, {subreddit}, {title}
- Variables are case-sensitive

For more help, see [FAQ and Troubleshooting](FAQ-Troubleshooting.md).

