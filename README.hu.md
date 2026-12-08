[English](README.md) · **Magyar**

# firefox-kpplify

Safari-stílusú `userChrome.css` Firefoxhoz, 2020 júliusából. Letisztítja a Firefox felületét, és [vinceliuice](https://github.com/vinceliuice) [WhiteSur](https://github.com/vinceliuice/WhiteSur-kde) KDE-témájához illeszkedik. A [Safari Adaptive Dark](https://addons.mozilla.org/en-US/firefox/addon/safari-adapt-dark/) Firefox-témára épül.

A CSS nagy része más szerzőktől származik; lásd: [Köszönetnyilvánítás](#köszönetnyilvánítás).

![A userChrome.css működés közben](images/intro.png)

## Mit változtat

A `chrome/userChrome.css` változtatásonként egy modult importál:

| Modul | Hatás |
| :-- | :-- |
| `centerurltext/` | Középre igazítja a címsor szövegét, ha nincs fókuszban |
| `findbar/` | Lebegő keresősáv az oldal tetején |
| `hidetab/` | Elrejti a lapsávot, ha csak egy lap van nyitva |
| `hideui/` | Elrejti a főmenü gombját |
| `privacyshield/` | Láthatóan tartja a követés elleni védelem (pajzs) ikonját |
| `tabbottom/` | Az eszköztár alá helyezi a lapokat |
| `tabbrowser/` | A lap bezárógombját csak rámutatáskor mutatja |

A `chrome/userContent.css` a `scrollbar/` modult importálja, amely vékony, sötét görgetősávot ad.

## Telepítés

1. Az `about:config` oldalon állítsa a `toolkit.legacyUserProfileCustomizations.stylesheets` értékét `true`-ra.
2. Másolja a `chrome` mappát a Firefox-profil mappájába (az `about:support` oldalon a *Profilmappa* sorban látható).
3. Indítsa újra a Firefoxot.

Lásd még a [userChrome.css útmutatót](https://www.userchrome.org/how-create-userchrome-css.html). A CSS a 2020 közepi Firefoxhoz készült; a későbbi verziókban sok szelektor megváltozott, ezért egyes modulok már nem feltétlenül működnek.

## Tervezett változtatások

A meg nem valósult ötletek a [TODO.md](TODO.md) fájlban vannak.

## Köszönetnyilvánítás

A [COPYRIGHT.md](COPYRIGHT.md) sorolja fel a fájlba összegyűjtött forrásokat:

- [jdevlin](https://support.mozilla.org/en-US/user/jdevlin) – [Mozilla Support-válasz](https://support.mozilla.org/en-US/questions/1276775)
- [mrbiggs86](https://support.mozilla.org/en-US/user/mrbiggs86) – [Mozilla Support-válasz](https://support.mozilla.org/en-US/questions/1008218); a `hideui/` eredeti szerzője

A `findbar/`, `hidetab/`, `tabbottom/` és `tabbrowser/` modul a [MrOtherGuy/firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks) projektből származik Mozilla Public License 2.0 alatt, ahogy az egyes fájlok elején szerepel.

## Állapot

Archivált. Referenciának megőrizve, nem karbantartott.

## Licenc

Licencfájl nincs mellékelve. A saját módosításaimra minden jog fenntartva. A firefox-csshacks modulok Mozilla Public License 2.0 alatt állnak; a többi átvett rész szerzőik és forrásaik feltételei alá tartozik.

## Szerző

Bozsik Armand Viktor, a fenti szerzők munkáinak összeállításával.
