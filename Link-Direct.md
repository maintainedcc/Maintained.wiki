# Link Direct

Maintained Link Direct is the service that supersedes the old Maintained Link Hubs service.

### What is Link Direct?

Link Direct allows users to enter in redirect URLs for badges on their Maintained dashboard. It allows the user to update where their badge redirect URLs point to (in Markdown, text, links, or other places) all without ever having to update or commit anything new.

### How does Link Direct work?

When copying the markdown, the URL on click follows the pattern `https://maintained.cc/User/Project/BadgeID/redirect`. This takes the user to a special page that displays the badge's actual redirect URL and allows the user to determine if they want to click on it or not.

### What are the benefits of Link Direct?

Users can now more effectively see the URL they are being taken to before they ever actually click on the link. This can increase trust in badges linking to resources.

Project and repository managers can now edit URLs easily and quickly without manually editing all instances of the badge itself in READMEs and web references.

### How is this different from Link Hubs?

Link Hubs provided an overview of all the project's redirect URLs in one place. This was deemed (for now) out of scope for this project, which focuses on being able to edit individual badges very easily, not providing a "link to" service. It also involved an endpoint that caused data to be much more exposed to the public.

### Migration Steps

If you used Link Hubs before, there is no action needed to migrate to the new Link Direct service. The same URL is used in both services. Because everything is instantly transferred over, Link Hubs will no longer be supported or accessible.