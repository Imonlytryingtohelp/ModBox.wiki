# Configuration

ModBox is designed to be flexible and subreddit-aware. Many of its custom behaviors are configured through Reddit wiki pages, and some settings are available in the in-browser settings UI.

## Wiki-based configuration

ModBox looks for configuration in standard wiki pages. These are the main ones used by the extension:

| Configuration area | Default wiki page |
| --- | --- |
| Removal reasons | `modbox/removalreasons` |
| Quick actions | `modbox/quickactions` |
| Playbooks | `modbox/playbooks` |
| Canned replies | Moderator provided wiki page |
| Toolbox data | `toolbox` |

These pages are optional. If they are missing, ModBox will fall back to built-in defaults and continue to function.

## Removal reasons

The removal reasons page is used to store the pool of reasons moderators can choose from when removing content.

This is helpful for:

- consistency across moderators
- structured moderation records
- rule-aligned categories

ModBox also supports Toolbox-style removal reason data layout compatibility.

See [[Removal Reasons]] for a fuller explanation of what removal reasons are, what they can do, and how to set them up.

## Quick actions

Quick actions are prebuilt buttons for recurring moderator tasks.

These are useful for tasks like:

- Repeated moderator comments.
- common post cleanup flows
- shorthand actions for highly repeated moderation steps

## Playbooks

Playbooks are more advanced than quick actions. A playbook can chain several moderation tasks into a single action.

Typical playbook patterns include:

- remove + note + ban
- approve + reply + notify
- comment + flair + modmail action

## Canned replies

Canned replies are reusable message templates not related to mod duties.

They are ideal for:

- standard replies to users
- things that need to be repeated consistently

[[Configuration guide|Canned-Replies]]

## Extension settings

Some settings can be managed directly through the ModBox settings interface. These include:

- theme mode
- queue behavior
- auto-close options
- comment nuke handling
- UI display preferences

Access the settings UI from the ModBox queue box or the relevant panel in the extension.

See [[Settings GUI]] for the complete settings-tab guide and save workflow.

## Toolbox compatibility

ModBox can read Toolbox-style wiki content, especially for:

- removal reasons
- usernotes
- common moderation config formats

This is important for moderators who already have a subreddit configured for Toolbox and want to move to ModBox without rebuilding their workflow from scratch.

## Best practices for wiki configuration

- Keep removal reasons clear and rule-based.
- Use quick actions only for workflows that are genuinely repetitive.
- Keep playbooks short and understandable.
- Make canned replies concise and useful.
- Review wiki content periodically so the moderation workflow stays consistent over time.

## Example configuration flow

1. Create or edit the relevant wiki page for your subreddit.
2. Load the page in ModBox.
3. Test the option from a real post or comment.
4. Confirm the result matches the moderator process you expect.

---

See also: [[Quick Start]], [[Features]], [[Troubleshooting]]
