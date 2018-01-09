# Discord API-Applikation

Gehe auf diese Seite: [Discord API](https://discordapp.com/developers/applications/me) (Du musst dich unter Umständen anmelden)

Erstelle eine Applikation

![Create Application](https://imgur.com/FDkbGjL.png)

Gib einen Namen ein (Dieser Name wird später wie im Bild markiert angezeigt) und clicke dann auf `Create App!`

![Applicationname](https://imgur.com/aW1j1Bm.png)

Ganz oben steht nun die Client ID - Gib diese bei `clientid` in `settings.json` ein

![ClientID](https://imgur.com/M9Hv4TI.png)

Scrolle nach unten und klicke auf `Enable Rich Presence`

![Enable Rich Presence](https://imgur.com/q00JtPM.png)

Lade hier nun deine Bilder hoch, die später in deinem Spiel angezeigt werden können

![upload assets](https://imgur.com/rggKAFC.png)

### WICHTIG!

- Bilder mit dem Typ "small" werden nur als kleines Rundes Bild angezeigt, Bilder des Typs "large" nur als quadratische Hauptbilder.
- Die Mindestauflösung pro Bild beträgt 512x512 Pixel
- Merke dir den Namen, den du für das Bild eingegeben hast. Dieser sollte am Besten aus Kleinbuchstaben und Unterstrichen bestehen. Den Namen benötigst du dann
[hier](https://github.com/AstroGD/nodejs-discord.js-richpresencechanger/wiki/Status-%C3%A4ndern)

Clicke nun auf `Save Changes` - Tada. Die Applikation ist fertig und bereit, eingesetzt zu werden


***


### ZUSATZ: Benutzung von Rich Presence mit mehreren Accounts

Solltest du deine Applikation mit mehreren Discord Accounts benutzen wollen, musst du sie erst freischalten. Der Account mit dem du dich bei der Erstellung angemeldet hast, ist schon gewhitelisted.

Um einen Account zu Whitelisten, gib seinen Benutzernamen und Discriminator ein (Beispiel#1234)
Du kannst bis zu 50 Benutzer whitelisten.

![Whitelist](https://imgur.com/Fedi0Kb.png)