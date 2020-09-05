# Maintained Link Hubs

## !!! Deprecated

Link Hubs are deprecated and are now replaced by [Maintained Link Direct](https://github.com/SDBagel/Maintained/wiki/Link-Direct).

If you used Link Hubs, you may need to update your badge URLs in your Markdown. Get more details on the Link Direct wiki page.

***

Maintained Link Hubs are a fantastic way to centralize and organize important resources related to your project in one place. Use Link Hubs for documentation, download sources, important wiki pages, sponsor information, and more. Link Hubs share the same characteristics as Maintained badges themselves - meaning you can update the titles and values of badges as well as a redirect link specific to the project's Link Hub.

Link Hubs are optional and by default, badges are not displayed on them.

## Setting up a Link Hub

Each project by default has a Link Hub associated with it. It takes the form of `https://maintained.cc/Username/Project/hub`.

Upon navigating to the hub, you'll notice there are no badges displayed. To add a badge to the hub:
- Click the Gear (⚙) icon on a badge in your dashboard to open settings
- Click `→ Advanced Settings` in the dialog that pops up. You'll see a field that says `Link Hub URL`. 
- Enter a URL in this field and click `Apply Options` to save your changes.

You should now see the badge appear on the hub's page. A badge **must** have a URL associated with it to appear on the Link Hub.

To remove a badge from the hub, edit the URL in settings to be blank, then click Apply. This removes the badge from the hub.

## Linking to a Link Hub

When a badge is associated with a Link Hub URL, the default markdown copied by the `<>` icon in the dashboard will now automatically link the badge to your project's Link Hub.

Alternatively, edit the Markdown of a badge to link to the hub using the URL scheme listed above.

Note that this does not update any existing badges or change existing badge behaviour.

## Limitations

Link Hubs are in technical preview and do not currently support dynamic value sources or Mono badges.