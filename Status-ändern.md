# Rich Presence Status ändern

Um den Status zu ändern, musst du erstmal welche erstellen. - Das zeige ich dir hier


***

Öffne `presences.json`

`"on":{
    "details": "Online!",
    "largeImageKey": "example_name_large",
    "smallImageKey": "example_name_small",
    "smallImageText": "Small Image Text",
    "largeImageText": "Large Image Text"
  },`

Dies ist ein Beispielstatus. "on" ist hierbei der Befehlsname, den du nacher in der Commandozeile eingibst.

- "details" ist der Text, der im Bild unten als "Abwesend :(" angezeigt wird
- Bei "largeImageKey" gibst du den Namen des Bildes in deine Applikation ein, welches du groß anzeigen möchtest. (Im Bild das Rechteckige Bild)
- Bei "smallImageKey" gibst du den Namen des Bildes in deine Applikation ein, welches du groß anzeigen möchtest. (Im Bild das kleine runde Bild neben dem Rechteckigen)
- "largeImageText" ist der Text, der erscheint, wenn du über das große Bild mit dem Mauszeiger fährst
- "smallImageText" ist der Text, der erscheint, wenn du über das kleine Bild mit dem Mauszeiger fährst

![Overview](https://imgur.com/7qSLiJ1.png)

Keine Ahnung, was largeImageKey, smallImageKey oder Applikation ist? - Klicke [hier](https://github.com/AstroGD/nodejs-discord.js-richpresencechanger/wiki/Discord-API-Applikation-erstellen-und-einstellen)


***


Speicherst du nun die Datei, ist dein Status fertig. Wie du ihn aufrufst erfährst du [hier](https://github.com/AstroGD/nodejs-discord.js-richpresencechanger/wiki/Befehls%C3%BCbersicht)