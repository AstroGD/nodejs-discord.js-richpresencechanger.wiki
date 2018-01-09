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

"details" ist der Text, der im Bild unten als "Abwesend :(" angezeigt wird
"largeImageKey" ist der Name eines Bildes des Typs "large" in deiner Applikation (Im Bild mein graues Profilbild)
"smallImageKey" ist der Name eines Bildes des Typ "small" in deiner Applikation (Im Bild das kleine runde Bild neben meinem grauen Profilbild)
"largeImageText" ist der Text, der erscheint, wenn du über das große Bild mit dem Mauszeiger fährst
"smallImageText" ist der Text, der erscheint, wenn du über das kleine Bild mit dem Mauszeiger fährst

![Overview](https://imgur.com/P72uj3J.png)

Keine Ahnung, was largeImageKey, smallImageKey oder Applikation ist? - Klicke [hier](https://github.com/AstroGD/nodejs-discord.js-richpresencechanger/wiki/Discord-API-Applikation-erstellen-und-einstellen)


***


Speicherst du nun die Datei, ist dein Status fertig. Wie du ihn aufrufst erfährst du [hier](https://github.com/AstroGD/nodejs-discord.js-richpresencechanger/wiki/Befehls%C3%BCbersicht)