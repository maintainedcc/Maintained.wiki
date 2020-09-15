## Link Direct

![https://maintained.cc/SDBagel/Maintained/6/redirect](https://maintained.cc/SDBagel/Maintained/6)

Maintained Link Direct is the service that supersedes the old Maintained Link Hubs service.

### What is Link Direct?

Link Direct allows users to enter in redirect URLs for badges on their Maintained dashboard. It allows the user to update where their badge redirect URLs point to (in Markdown, text, links, or other places) all without ever having to update or commit anything new.

### How do I use Link Direct?

In your dashboard, do the following:

- Select or create a new badge
- Open the settings menu by clicking the gear (⚙) icon
- Click "Advanced Settings" at the bottom
- Paste a redirect URL into the Link Direct URL field
- Click "Apply Changes"
- Copy the Markdown

⚠ Note: You may need to update your badge Markdown in your README or Markdown if you added the badge to your code prior to setting a redirect URL.

### How does Link Direct work?

When copying the markdown, the URL on click follows the pattern `https://maintained.cc/User/Project/BadgeID/redirect`. This takes the user to a special page that displays the badge's actual redirect URL and allows the user to determine if they want to click on it or not.

### What are the benefits of Link Direct?

Users can now more effectively see the URL they are being taken to before they ever actually click on the link. This can increase trust in badges linking to resources.

Project and repository managers can now edit URLs easily and quickly without manually editing all instances of the badge itself in READMEs and web references.

### How is this different from Link Hubs?

Link Hubs provided an overview of all the project's redirect URLs in one place. This was deemed (for now) out of scope for this project, which focuses on being able to edit individual badges very easily, not providing a "link to" service. It also involved an endpoint that caused data to be much more exposed to the public.

### Migration Steps

If you used Link Hubs before, you may need to update your URLs in your Markdown. Instead of using the `User/Project/hub` URL scheme, Maintained Link Direct uses `https://maintained.cc/User/Project/BadgeID/redirect` as the URL scheme. If you aren't sure, you can always copy the Markdown of your badge in your dashboard again. This will give you the correct, updated link of the badge.

Nothing needs to be changed in your Maintained dashboard. Existing badges in Maintained with or without a link attached to them do not need to be altered.