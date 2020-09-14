## Icons and Logos

Maintained badges support adding popular brand logos on your badges through an implementation of the `simpleicons` library.

### Usage

- Find an icon you want to use on [simpleicons.org](https://simpleicons.org)
- Remove all spaces from the icon name. Case does not matter. For example, `Stack Overflow` becomes `stackoverflow`, while `1password` stays the same.
- In the Maintained dashboard, add `:YourIconName:` to the beginning of the badge text. Maintained will try and process this to an icon.
- Check that the icon appears in the badge.

### With Dynamic Value Sources

Badge icons are 100% compatible with dynamic value sources. Enter the icon as normal into the value portion. The rest of the value is treated as fallback text like normal. The icon will appear with the DVS value fetched.

### Example
[![https://maintained.cc/SDBagel/MaintainedWiki/2](https://maintained.cc/SDBagel/MaintainedWiki/2)](https://maintained.cc/SDBagel/MaintainedWiki/2/redirect)

This badge's text is `:github: Badge with Icon`.

### Restrictions

- Icons `:iconname:` must start at the beginning of the text. So, `text :iconname:` won't work.
- A field (title or value) cannot have more than one icon. Only the first icon listed will be rendered.