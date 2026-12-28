# Anleitung: Echo Show 5 mit Kachel OS

Für den Echo Show 5 (1. Generation) ab Version 0.1.0-b4, zusammen mit dem Kachel Manager ab 1.0.9 in Home Assistant.
Alle Beispiele sind erfunden.

**Inhalt:** [Bedienen](#bedienen) · [Sprechen](#sprechen) · [Timer und Zähneputzen](#timer-und-zähneputzen) · [Morgens](#morgens) ·
[Lüften](#lüften-nach-dem-duschen) · [Nachts](#nachts) · [Wetter](#wetter) · [Bildschirmschoner](#bildschirmschoner) · [Einrichten](#einrichten-im-kachel-manager) ·
[Updates](#updates) · [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

## Bedienen

| Du machst | Das passiert |
|---|---|
| Kachel antippen | schaltet das Gerät oder öffnet seine Karte |
| Lampe gedrückt halten | Karte mit Regler für die Helligkeit, je nach Lampe auch Weißton und Farbe |
| Nach links oder rechts wischen | nächste oder vorige Seite |
| Zahnrad oben rechts | Einstellungen |
| Tasten oben am Gerät | lauter, leiser, Mikrofon aus und an |

Leuchtet das rote Licht, sind die Mikrofone in der Hardware getrennt. Einschalten geht nur mit der Taste am Gerät, nicht aus der Ferne.

## Sprechen

1. Weckwort sagen, zum Beispiel „Okay Nabu“.
2. Den Ton abwarten.
3. Frei fragen: „Stell einen Timer auf 5 Minuten“, „Licht aus“, „Wie wird das Wetter morgen?“

Ein zweites Weckwort wählst du unter **Einstellungen → Sprachassistent → Weckwort 2**. Beide Wörter funktionieren dann gleichzeitig.

### Weckwort üben

Ab Version 0.1.1-b6 prüft das Gerät, wie gut es euch hört, und stellt sich auf Wunsch darauf ein. Das dauert je Person etwa zwei Minuten.

1. Musik ausschalten. **Einstellungen → Sprachassistent → Weckwort üben → Öffnen**.
2. Oben das Weckwort wählen und bei **Stimme 1** auf **Üben** tippen.
3. Das Wort 20-mal ganz normal sagen, mit kurzer Pause dazwischen. Jeder Strich ist eine Aufnahme. Am besten von den Stellen aus, an denen ihr es sonst auch sagt.
4. Die zweite und dritte Person machen dasselbe bei **Stimme 2** und **Stimme 3** (die dritte ab Version 0.1.1-b7). Wer allein oder zu zweit ist, lässt die übrigen leer.
5. Schlägt das Gerät eine bessere Schwelle vor, mit **Übernehmen** einstellen. Es hört euch dann öfter, reagiert aber eher mal aus Versehen.

**Was mit den Aufnahmen passiert:** Aufgenommen wird nur, wenn du auf „Üben“ tippst. Behalten werden nur die einzelnen Wörter, und nur
auf dem Gerät. Der **Papierkorb** entfernt sie nach einer Rückfrage, für jede Stimme einzeln. Übt nur, wenn alle im Raum einverstanden sind.
Was der Assistent versteht und schaltet, bestimmt dein Home Assistant.

### Aus dem Alltag lernen

Ab Version 0.1.1-b8, ab Werk aus: **Einstellungen → Sprachassistent → Aus dem Alltag lernen**.

Eingeschaltet hebt das Gerät jedes Mal 2,5 Sekunden Ton auf, wenn es ein Weckwort hört oder fast gehört hat. Mit diesen Schnipseln lässt
sich ein eigenes Weckwort-Modell trainieren. Das passiert nicht von selbst, sondern auf einem Rechner bei dir zu Hause.

- Die Schnipsel liegen nur auf dem Gerät, bis du sie selbst für ein Training abholst. Nach 30 Tagen löscht es sie.
- **Ausschalten löscht alle Schnipsel sofort.**
- Bei Anrufen und beim Gegensprechen hebt es nichts auf.
- Sag allen im Haushalt Bescheid, bevor du es einschaltest. Auch Gäste können zu hören sein.

## Timer und Zähneputzen

**Timer** stellst du per Sprache, auch mehrere und mit Namen. Ein laufender Timer steht oben in der Kopfzeile. Ein Tipp darauf zeigt alle
Timer mit „Stopp“.

**Zähne putzen:** Tippe auf die Kachel, die du dafür angelegt hast. Der Ring läuft 3 Minuten (oder 2) und zeigt, wo du gerade putzt:

1. oben rechts
2. oben links
3. unten links
4. unten rechts

Bei jedem Wechsel kommt ein leiser Ton, am Ende „Fertig!“ mit einer deutlichen Tonfolge (ab Version 0.1.0-b6). „Abbrechen“ beendet den Timer. Nachts läuft er gedimmt und ohne Töne.

## Morgens

**Morgenübersicht.** Kommst du morgens in den Raum, erscheint sie von selbst: Uhrzeit, Wetter, der nächste Termin mit Abfahrtszeit und Hinweise.
Sie kommt einmal am Tag für jede erkannte Person. Nach 3 Minuten geht sie weg, ein Tipp schließt sie sofort. Es gibt keinen Ton.
Ist nicht klar, wer da ist, stehen die Termine von allen darauf.
Wer an der Uhr erkannt wird, wird mit Namen begrüßt (ab 0.1.0-b9 und Kachel Manager 1.0.13, dort abschaltbar).

**Gleich losfahren.** Hat ein Termin einen Ort, rechnet der Kachel Manager die Abfahrt aus:

| Wann | Was du siehst |
|---|---|
| ab 30 Minuten vorher | kleine blaue Anzeige in der Kopfzeile |
| ab 10 Minuten vorher | breiter oranger Balken, dazu einmal ein Gong, wenn jemand da ist |
| ab der Abfahrtszeit | roter Balken „Jetzt los!“ |
| 15 Minuten danach | weg |

Ein Tipp auf die Anzeige oder den Balken zeigt Termin, Ort, Abfahrt und Fahrzeit.

**Hinweise** in der Übersicht: Regen, Müllabfuhr heute und morgen, Geburtstage, offene Fenster bei Kälte, Unwetter, Ladestand des Autos.
Offene Fenster und schwere Unwetter erscheinen auch sonst als Zeile über den Kacheln. Ein Tipp entfernt sie.

**Musik am Morgen.** Dein Sender startet leise und wird langsam lauter. „Stopp“ in der Übersicht oder am Player beendet ihn für den Tag.
Er endet auch, wenn eine Weile niemand da ist.

**Musikseite.** Startet Musik, erscheint der Player groß. Nach 3 Minuten ohne Berührung wird er von selbst zur kleinen Leiste oben (ab 0.1.0-b9),
die Musik spielt weiter. Ein Tipp auf die Leiste öffnet ihn wieder. Die Zeit stellst du am Echo unter **Einstellungen → Ton → Musikseite minimieren** ein.

## Radio

Ab Version 0.1.1-b1 kann das Gerät eine eigene Radio-Seite haben. Sie ist die zweite Seite: Auf der Startseite einmal nach links wischen.

- **Sender starten:** antippen. Der laufende Sender ist türkis.
- **Stopp und Start:** die große runde Taste.
- **Lautstärke:** − und + oder auf dem Balken tippen und ziehen.
- **Aus nach …:** Jeder Tipp geht weiter: 15, 30, 60 Minuten, nie.

Es gibt drei Ansichten:

| Ansicht | So geht es |
|---|---|
| **Senderwand** | Jeder Sender ist eine große Taste |
| **Skala** | Auf der Skala wischen oder ‹ und › tippen. Der Sender unter dem roten Strich startet. Die ersten vier Sender haben feste Tasten |
| **Liste und Player** | Links die Liste nach oben und unten schieben, rechts steht groß, was läuft |

Umschalten kannst du am Gerät unter **Einstellungen → Seiten → Radio-Seite** oder im Kachel Manager. Auf der Skala und dem Lautstärkebalken
blättert Wischen nicht, daneben schon. Verlässt du die Seite, spielt das Radio in der kleinen Leiste oben weiter.

**Einrichten:** im Kachel Manager (ab 1.0.14) beim Gerät unter **Funktionen → Radio-Seite**: einschalten, Lautsprecher wählen, Sender suchen und
hinzufügen, speichern. Bis zu zwölf Sender passen darauf.

## Gewicht

Ab Version 0.1.1-b9 mit Kachel Manager 1.0.24. Erkennt das Gerät dich an der Uhr, steht oben ein kleines Schild, zum Beispiel
„84,2 ↘ 83,6 kg“: dein Gewicht heute und das erwartete in zwei Wochen.

- **Grün:** auf dem Weg zum Zielgewicht. **Orange:** davon weg. **Grau:** bleibt gleich, oder es ist kein Ziel eingetragen.
- Die Prognose rechnet mit den letzten zwei Wochen und ist nur eine grobe Richtung. Bei zu wenigen Messungen steht nur das Gewicht da.
- Alle im Raum können es lesen. Nachts ist es weg.

**Einrichten:** im Kachel Manager unter **Funktionen → Morgen und Raum → Gewicht** je Person den Sensor für das Gewicht und, wenn du magst,
für das Ziel wählen. **Ausschalten:** dort oder am Gerät unter **Einstellungen → Automatik → Gewicht zeigen**.

## Lüften nach dem Duschen

Ist die Luft deutlich feuchter als sonst, erscheint „Das Bad ist feucht“:

- **Stoßlüften** startet die Lüftung. Die Karte zeigt dann die Restzeit, **Ausblenden** schließt sie, die Lüftung läuft weiter.
  Solange steht oben ein Lüfter mit den Minuten (ab Version 0.1.0-b5). Ein Tipp darauf holt die Karte zurück.
- **Nicht jetzt** schließt die Karte, bis es das nächste Mal feucht wird.
- **Von selbst lüften:** Auf Wunsch startet die Lüftung ohne Tippen, nur nicht in den Nachtstunden. Der Schalter steht am Gerät unter
  **Einstellungen → Automatik** (ab Version 0.1.1-b2) und im Kachel Manager.
  Ist es fünf Minuten nach einem Lauf noch feucht, startet sie erneut, höchstens dreimal (ab Kachel Manager 1.0.23).

Was normal ist, lernt der Kachel Manager selbst aus dem letzten Tag. In der ersten halben Stunde nach dem Einschalten kommt deshalb noch nichts.

## Nachts

In den Nachtstunden bleibt der Bildschirm dunkel.

- Kommt jemand herein, erscheint 2 Minuten lang eine schwache rote Uhr.
- Ein Tipp zeigt die Kacheln stark gedimmt, 30 Sekunden nach der letzten Berührung wird es wieder dunkel.
- Übersicht, Balken, Hinweise, Gong und Musik schweigen, Antworten sind leiser.
- **Wecker und eigene Timer klingeln immer.**

**Lieber gleich alles sehen:** Ab Version 0.1.0-b8 (Kachel Manager ab 1.0.12) stellst du bei „Nachts Ruhe“ den Punkt „Wenn jemand kommt“ auf
**„Kacheln, normal hell“**. Dann gehen beim Hereinkommen und bei einem Tipp die Kacheln in normaler Helligkeit an. 2 Minuten nach der letzten
Berührung wird es wieder dunkel, die Zeit ist einstellbar. Still bleibt es trotzdem.

**Sehr früh los:** Auf Wunsch zeigt der Bildschirm Übersicht und Abfahrt auch in den Nachtstunden, wenn ein früher Beginn im Kalender steht. Ton gibt es
dabei nicht. Der Schalter steht im Kachel Manager bei der Morgenübersicht.

Die Nachtstunden stellst du unter **Einstellungen → Bildschirm** ein.

## Wetter

Ein Tipp auf die Wetterkachel öffnet die Wetterseite. Links steht das Wetter jetzt, rechts wählst du „Täglich“ (fünf Tage) oder „Stündlich“
(die nächsten acht Stunden).

## Bildschirmschoner

Ab Version 0.1.0-b7 zeigt das Gerät große Karten, wenn eine Weile niemand tippt. Fotos brauchst du dafür nicht. Ab Werk ist er aus.

1. **Einstellungen → Bildschirm → Bildschirmschoner** öffnen und **„Karten zeigen“** einschalten.
2. Unter **„Beginnt nach“** wählen, wie lange vorher niemand getippt hat.
3. Themen einzeln an- oder ausschalten: **Wetter**, **Nächster Termin**, **Laufende Timer**, **Fußball**.

Die Karten wechseln alle 15 Sekunden, oben stehen immer Uhrzeit und Datum. Gibt es zu einem Thema gerade nichts, fällt seine Karte weg.
**Photovoltaik und Elektroauto** (ab Version 0.1.1-b3, Kachel Manager ab 1.0.19): Wähle im Kachel Manager unter **Funktionen →
Energie und Auto** die Sensoren, dann kommen die beiden Karten von selbst dazu. Am Gerät schaltest du sie einzeln aus.
**Nachrichten** (ab Version 0.1.1-b4, Kachel Manager ab 1.0.20): Schlagzeilen der Tagesschau aus Inland, Ausland und Wirtschaft, mit Bild.
Ab Werk aus; einschalten unter **Bildschirmschoner → Nachrichten**. Ohne Bilder geht es auch: im Kachel Manager unter **Funktionen →
Extras → Nachrichten** den Schalter **„Mit Bildern“** ausschalten. Die Bilder lädt das Gerät direkt bei der Tagesschau.

Ab Version 0.1.1-b5 öffnet **ein Tipp auf die Schlagzeile** die Meldung zum Lesen. Mit **Vorige** und **Nächste** blätterst du, **Kacheln**
bringt dich zurück. Wer das nicht möchte, schaltet **„Schlagzeile antippen“** aus.

**Vier Karten für den Alltag** (ab Version 0.1.1-b5, Kachel Manager ab 1.0.21). Sie kommen nur, wenn es etwas zu sagen gibt:

| Karte | Was sie zeigt | Wann |
|---|---|---|
| **Unwetter** | die Warnung und wie lange sie gilt | sofort und als erste Karte, solange sie gilt |
| **Müll** | welche Tonne raus muss und was danach kommt | am Vorabend ab 17 Uhr, am Abholtag bis 10 Uhr |
| **Noch offen** | Fenster, Türen, Garage und Schlösser, die noch offen sind, und seit wann | abends ab 20 Uhr |
| **Auto am Morgen** | ob die Ladung für die Wege zu deinen heutigen Terminen reicht | morgens bis 12 Uhr |

- **Einrichten:** meist nichts. Die Karten nehmen den Abfallkalender, die Warnungen und das Auto, die im Kachel Manager schon gewählt sind.
  Uhrzeiten, Warnstufe und Reserve änderst du dort unter **Funktionen → Extras**.
- **Ausschalten:** jede einzeln am Gerät unter **Bildschirmschoner**, oder im Kachel Manager.
- **Eine Karte fehlt?** Dann gibt es gerade nichts zu melden, oder ihre Quelle ist nicht gewählt. Das Auto braucht Termine mit
  eingetragenem Ort.

Wischen blättert, ein Tipp auf die anderen Karten holt die Kacheln zurück. In den Nachtstunden kommt der Bildschirmschoner nicht.

## Hell und dunkel
**Einstellungen → Bildschirm → Tag- und Nachtmodus:** hell, dunkel oder (ab Version 0.1.1-b3) **Automatisch**. Dann richtet sich
der Bildschirm nach dem Licht im Raum und wechselt, wenn es etwa eine Minute lang hell oder dunkel ist.

Der Termin kommt aus den Kalendern, die im Kachel Manager (ab 1.0.11) unter „Morgen und Raum“ gewählt sind. Den Verein für Fußball wählst du
dort unter **Funktionen → Extras → Fußball**.

## Einrichten im Kachel Manager

Alles unter „Morgens“, „Lüften“ und „Nachts“ ist ab Werk aus. Du findest es im Kachel Manager beim Gerät unter
**Funktionen → Morgen und Raum**. Jede Funktion hat ihren eigenen Schalter.

Ist eine Funktion eingerichtet, schaltest du sie auch am Gerät (ab Version 0.1.1-b2, Kachel Manager ab 1.0.17): **Einstellungen → Automatik** für Lüften,
Morgens, Zähneputzen und Musik am Morgen, **Einstellungen → Bildschirm** für „Nachts Ruhe“. Es sind an beiden Orten dieselben Einstellungen.

1. **Wer ist im Raum.** Lege je Person einen Namen an und wähle ihre Uhr oder ihr Handy: einen Sensor, der den Raum meldet, zum Beispiel aus
   der Integration Bermuda. Trage ein, wie die Uhr den Raum nennt. „Zählt erst nach“ verhindert, dass Vorbeigehen zählt.
   Statt der Uhr gehen auch ein Bewegungsmelder oder das Licht. Beide wissen aber nicht, wer da ist.
2. **Termine.** Wähle die Kalender. Ein Termin gehört zu der Person, deren Name darin steht, zum Beispiel „Anna Sport“. Weitere Wörter kannst
   du ergänzen. Ein Termin ohne Namen gilt für alle.
3. **Dienste.** Für ganztägige Einträge gibst du das Wort im Kalender, Abfahrt und Beginn selbst an.
4. **Lüften.** Wähle den Feuchte-Sensor und womit die Lüftung startet. Von selbst startet sie nur, wenn du das eigens einschaltest.
5. **Musik.** Trage den Sender so ein, wie er in Music Assistant heißt, wähle den Lautsprecher und schalte das Radio je Person ein.
6. **Zahnputz-Timer.** Lege die Taste „Zahnputz-Timer“ des Geräts auf eine Kachel. Für einen Sprachbefehl drückst du dieselbe Taste in einer
   Automation von Home Assistant.

## Updates

Neue Versionen erscheinen in Home Assistant und im Kachel Manager. Das Gerät installiert nichts von selbst. Startet eine neue Version nicht
sauber, kommt die vorige zurück.

**Nach dem Update** (ab Version 0.1.1-b10) geht der Bildschirm von selbst an und zeigt die Startseite mit einer Karte, auf der die Änderungen stehen. Tippe auf
**OK**, dann ist sie weg. Nachts bleibt der Bildschirm dunkel, die Karte wartet bis zum Tag. Ausschalten kannst du das unter
**Einstellungen → Allgemein → Neues nach Updates zeigen**.

## Wenn etwas nicht klappt

| Problem | Das hilft |
|---|---|
| Die Morgenübersicht kommt nicht | Meldet die Uhr den Raum genau so, wie er im Kachel Manager steht? Liegt die Uhrzeit im Zeitraum? Kam sie heute schon? |
| „Gleich losfahren“ fehlt | Der Termin braucht einen Ort, und die Person muss zu Hause sein |
| Termine stehen bei der falschen Person | Name oder Wörter der Person im Kachel Manager prüfen |
| Die Feuchte-Karte kommt nicht | In der ersten halben Stunde normal. Sonst „Meldet ab so viel über normal“ kleiner stellen |
| „Hat nicht geklappt. Nochmal?“ | Die Lüftung hat nicht reagiert. In Home Assistant prüfen, ob sie erreichbar ist |
| Es hört nicht zu | Leuchtet das rote Licht, die Mikrofon-Taste oben drücken |
| Es überhört das Weckwort oft | [Weckwort üben](#weckwort-üben) (ab Version 0.1.1-b6) und den Vorschlag übernehmen. Sonst in Home Assistant die Schwelle des Weckworts etwas senken |
| Es springt ungefragt an | In Home Assistant die Schwelle des Weckworts höher stellen, zum Beispiel auf 0,85 |
| Nichts von alledem erscheint | Läuft der Kachel Manager? Ohne ihn blendet das Gerät diese Anzeigen nach gut 2 Minuten aus |
