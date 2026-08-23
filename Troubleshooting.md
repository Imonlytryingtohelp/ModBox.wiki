# Troubleshooting

This page covers the common issues moderators face when ModBox is installed or configured for the first time.

## Buttons are missing

### Possible causes
- extension is not installed or enabled
- page was not refreshed after installation
- subreddit is not a moderated subreddit
- the site is not one of the supported Reddit layouts
- You have a poor internet connection

### What to do
- verify the extension is installed and enabled
- reload the Reddit page
- try a different moderated subreddit
- confirm your browser page is loading the expected Reddit domain
- Free up bandwidth on your network. 

## Overlay does not react

### Possible causes
- the item is not actionable for your mod permissions
- subreddit config or permissions are blocking the action
- the page is still loading or did not fully initialize

### What to do
- refresh the page and try again
- confirm you are a moderator with the required access
- check for console errors in the browser dev tools

## Queue bar is not appearing

### Possible causes
- queue bar is disabled in settings
- you're not on a supported queue page
- the page state did not fully initialize

### What to do
- open a recognized moderation queue or mod page
- check the ModBox settings for queue behavior
- reload the page and inspect the browser console if needed

## User notes or history are empty or missing

### Possible causes
- wiki or subreddit settings are not loaded yet
- user has no notes or no relevant metadata
- the subreddit is not configured for the expected data source

### What to do
- wait for the page to finish loading
- try a different user or item
- confirm the subreddit supports the workflow you are testing

## Removal reasons do not load

### Possible causes
- the expected wiki page has not been created
- wiki page content is malformed
- the subreddit does not have the required wiki page set up

### What to do
- create the relevant wiki page for your subreddit
- validate the JSON structure if you are editing the page manually
- confirm the ModBox wiki page names match the expected defaults

## Playbooks or quick actions are not showing

### Possible causes
- relevant wiki config page has not been created
- page content is missing or invalid
- config was saved under a different location or page name

### What to do
- confirm the wiki page names match the expected values
- review the config for broken JSON or schema mismatch
- reload the page after applying changes

## Common moderation troubleshooting checklist

Use this checklist when things look wrong:

1. Confirm the extension is enabled
2. Refresh the Reddit page
3. Verify your moderator permission level
4. Confirm the relevant wiki config page exists
5. Review settings in ModBox
6. Check the browser console for additional errors

---

See also: [[Configuration]], [[Features]], [[Quick Start]]
