## Dynamic Value Sources
![https://maintained.cc/SDBagel/Maintained/4](https://maintained.cc/SDBagel/Maintained/4?)

Dynamic Value Sources (DVS) is a way to allow your badges to update content based off an API endpoint.

The current DVS implementation is in preview.

### Adding a DVS to a Badge

In the dashboard, you can add, change, or remove a DVS for a badge.

- Create or find an existing badge
- Click the settings (⚙) icon
- Click "Advanced Settings" in the edit menu
- Edit the Dynamic Value Sources field
- Click "Apply Changes"

A blank DVS field indicates no dynamic value.

### Supported API return types

Currently, only plaintext APIs are supported. Whatever the API returns will be the badge's new value.

For example, this badge returns the plaintext API response from `https://wisdomduck.sdbagel.com/api/wisdom/dispense`.

[![https://maintained.cc/SDBagel/MaintainedWiki/1](https://maintained.cc/SDBagel/MaintainedWiki/1)](https://maintained.cc/SDBagel/MaintainedWiki/1/redirect)

### Fallback Text

If a badge's DVS value is set, the "Value" box on the dashboard is treated as fallback text. If the URL specified is invalid or returns an invalid response, the fallback text will be used.