# Voronoi-Taktiktafel

Moin Maurice,

hier ist deine Taktiktafel. Die Tafel rechnet die Voronoi-Zellen und Delaunay-Dreiecke live aus, während du Spieler verschiebst. Mit dem **Ablauf** kannst du Situationen Schritt für Schritt abspielen und sehen, wie sich die Räume verändern, zum Beispiel wenn dein Innenverteidiger andribbelt und der gegnerische Stürmer ihn anläuft.

Gebaut ist alles so, dass du es am Laptop mit Maus oder Trackpad bequem bedienen kannst. Auf Tablet und Handy läuft es aber auch.

Unten findest du alles, was die Tafel kann. Du musst nicht alles auf einmal lesen: Für den Anfang reichen „Starten“, „Spieler bewegen“ und „Ablauf“.

## Starten

**Online:** [hannesstuehrenberg.github.io/Taktiktafel](https://hannesstuehrenberg.github.io/Taktiktafel/). Einfach öffnen und loslegen, am besten als Lesezeichen speichern. Du hast dort immer die neueste Version, und geteilte Links lassen sich direkt anklicken.

**Offline:** Die ganze Tafel ist eine einzige Datei: [`taktiktafel.html`](taktiktafel.html). Lade sie herunter und öffne sie per Doppelklick im Browser. Du brauchst keine Installation und kein Konto. Online und offline speichern getrennt: Was du in der einen Variante sicherst, siehst du in der anderen nicht.

Alles, was du einstellst, speichert dein Browser automatisch. Wenn du die Tafel das nächste Mal öffnest, ist sie so, wie du sie verlassen hast.

## Zwei Modi

Oben im Panel wählst du, wie du arbeiten willst:

- **Ganze Mannschaften**: zwei komplette Elfen in einer Grundformation. Gut, um Formationen gegeneinander zu legen und die Raumaufteilung über das ganze Feld zu sehen.
- **Freie Situation**: Du stellst nur die Spieler aufs Feld, die für eine Szene wichtig sind, zeichnest Lauf- und Passwege ein und lässt dir die Situation am Ball bewerten.

Jeder Modus merkt sich seinen eigenen Stand. Du kannst also hin- und herwechseln, ohne etwas zu verlieren.

## Spieler bewegen

Das funktioniert in beiden Modi gleich:

| Aktion | Wirkung |
|---|---|
| Spieler ziehen | verschiebt ihn |
| **Umschalt** gedrückt halten und ziehen | verschiebt die ganze Mannschaft |
| Rahmen auf freier Fläche aufziehen | markiert alle Spieler darin als Gruppe |
| **⌘**-Klick (Mac) bzw. **Strg**-Klick (Windows) | nimmt einen Spieler in die Gruppe auf oder heraus |
| Langes Drücken (Touch) | nimmt einen Spieler in die Gruppe auf |
| Einen Spieler der Gruppe ziehen | verschiebt die ganze Gruppe |
| **Esc** | hebt die Gruppe auf |
| Klick auf einen Spieler | zeigt seine Anspielstationen (weiße Linien) und direkten Gegenspieler (gestrichelt), bei eingeschaltetem Voronoi auch seine Zelle |

### Ball

- Zieh den Ball an einen Spieler (näher als 3 m). Dann **klebt** er an ihm und läuft mit, wenn du den Spieler bewegst.
- **Doppelklick** auf einen anderen Spieler spielt ihm den Ball zu.
- Viele Auswertungen, etwa Deckungsschatten und Passwege, brauchen einen Spieler am Ball.

## Modus „Ganze Mannschaften“

**Aufstellung**: Für Heim und Gast wählst du je eine Formation, von 4-4-2 über 4-2-3-1 bis 3-5-2 und 5-4-1. Mit „Gegner auf dem Feld“ blendest du die Gastmannschaft aus und wieder ein. „Aufstellung zurücksetzen“ stellt alle Spieler auf ihre Grundposition zurück.

**Geometrie**:

- **Voronoi-Zellen** (Schalter): Jede Stelle des Feldes gehört dem Spieler, der ihr am nächsten ist. Die Zelle ist der Raum, den er zuerst erreicht.
- **Deckungsschatten** (Schalter): Der Bereich hinter einem Verteidiger, vom Ball aus gesehen. Wer im Schatten steht, ist nicht anspielbar. Dafür muss der Ball an einem Spieler kleben.
- **Delaunay-Netz**: verbindet Spieler, deren Zellen sich berühren. Im eigenen Team sind das die kurzen Passwege. Zur Wahl stehen Aus, Alle, nur Heim, nur Gast und Je Team.
- **Freiräume im Block von**: zeigt die größten leeren Kreise zwischen drei Gegenspielern. Der Mittelpunkt liegt am weitesten von allen dreien weg: dorthin laufen, dorthin passen.

**Auswertung**: Der Balken zeigt, wie viel Prozent der Fläche Heim und Gast kontrollieren. Bei eingeschalteten Freiräumen steht darunter eine Liste mit Radius und den beteiligten Spielern.

## Modus „Freie Situation“

**Spieler aufs Feld holen**: Unter dem Feld sitzt für jede Mannschaft eine Bank mit den Nummern 1 bis 11. Zieh Spieler von dort aufs Feld. Zum Entfernen zieh sie zurück auf die Bank, oder wähl sie aus und klick auf „Vom Feld nehmen“.

**Werkzeuge**:

- **Bewegen**: Spieler und Ball verschieben.
- **Laufweg**: Pfeil aufziehen, durchgezogene Linie.
- **Passweg**: Pfeil aufziehen, gestrichelte Linie.

Pfeile rasten an Spielern ein. Zum Biegen ziehst du den Punkt in der Mitte eines Pfeils. Klickst du einen Pfeil an, kannst du ihn zwischen Lauf- und Passweg umschalten, wieder gerade machen oder löschen. „Alle Pfeile löschen“ und „Feld leeren“ räumen auf.

**Spieler beschriften**: Wähl einen Spieler aus. Dann kannst du sein **Kürzel** ändern (bis zu 3 Zeichen, zum Beispiel „IV“ oder „ZM“) und eine **Notiz** dazuschreiben, die auf dem Feld neben ihm steht, etwa „Rückraum absichern“.

**Einblenden**:

- Passwege des Ballführenden bewerten
- Größte Lücke im verteidigenden Block
- Dreiecke je Team (Delaunay)
- Deckungsschatten der Verteidiger
- Raum je Spieler (Voronoi)

**Situationsanalyse**: Sobald der Ball an einem Spieler klebt, bewertet die Tafel die Szene:

- Wie viele Spieler stehen im Ballumfeld, also Über-, Unter- oder Gleichzahl?
- Steht der Ballführende frei, unter Druck oder eng gedeckt, und durch wen?
- Ist jeder Passweg offen, knapp oder zugestellt, und wie viel Raumgewinn bringt er?
- Eine **Empfehlung** für den besten Pass, grün eingezeichnet.
- Die größte Lücke im gegnerischen Block, wenn eingeschaltet.

## Ablauf: Situationen animieren

Unter dem Spielfeld liegt die Zeitleiste. Damit hältst du fest, wie sich eine Szene entwickelt, und spielst sie ab.

1. **Ausgangslage stellen**: Spieler und Ball so hinstellen, wie die Szene beginnt.
2. **„Ablauf beginnen“** klicken oder **N** drücken. Die aktuelle Aufstellung wird Schritt 1, und Schritt 2 ist sofort offen.
3. **Spieler den Weg entlangziehen**, den sie laufen sollen. Der Weg wird so aufgezeichnet, wie du ziehst: gerade, im Bogen oder in Schlangenlinien. Am alten Platz bleibt ein blasser Kreis, und eine gestrichelte Linie zeigt den Weg. Ziehst du einen Spieler zurück auf seinen blassen Kreis, ist der Weg gelöscht.
4. **„+ Schritt“** bzw. **N** für den nächsten Schritt. Beliebig oft wiederholen, bis zu 30 Schritte.
5. **Abspielen** mit dem runden Play-Knopf oder der **Leertaste**.

In der Zeitleiste:

- Die **nummerierten Marken** springen zu einem Schritt. Dort kannst du ihn bearbeiten.
- Den **orangen Punkt** ziehst du, um den Ablauf von Hand vor- und zurückzuspulen.
- Mit dem Papierkorb löschst du den aktuellen Schritt, mit dem Kreuz den ganzen Ablauf.
- Ein Klick aufs Feld hält die Wiedergabe an.

Beim Abspielen und beim Wechseln zwischen Schritten laufen alle Spieler genau ihre gezeichneten Wege. Alle eingeblendeten Räume, also Zellen, Netze, Schatten und Freiräume, verändern sich live mit. Ein Ballwechsel zwischen zwei Schritten wird als Pass animiert.

### Tastenkürzel für den Ablauf

| Taste | Wirkung |
|---|---|
| **Leertaste** | abspielen / anhalten |
| **←** **→** | voriger / nächster Schritt |
| **Pos1** / **Ende** | erster / letzter Schritt |
| **N** | neuer Schritt (bzw. Ablauf beginnen) |
| **Esc** | Wiedergabe anhalten |

## Weitere Tastenkürzel

| Taste | Wirkung |
|---|---|
| **⌘Z** / **Strg+Z** | rückgängig |
| **⇧⌘Z** / **Strg+Y** | wiederholen |
| **Tab** | springt von Spieler zu Spieler |
| Pfeiltasten (Spieler per Tab gewählt) | Spieler um 1 m verschieben, mit **Umschalt** um 5 m |
| **Enter** (Spieler per Tab gewählt) | Ball zu diesem Spieler passen |
| **Entf** | ausgewählten Spieler oder Pfeil entfernen (freie Situation) |

## Situationen speichern und teilen

Im Bereich **Situationen** im Panel:

- **Speichern**: Namen eingeben, zum Beispiel „Pressing hoch“, und auf „Speichern“ klicken. Die Situation erscheint als Karte mit einem Mini-Spielfeld. Enthält sie einen Ablauf, steht auf der Karte, wie viele Schritte er hat. Speicherst du unter einem vorhandenen Namen, wird die alte Situation ersetzt.
- **Laden**: Klick auf eine Karte holt die Situation aufs Feld. Mit ⌘Z kommst du zurück.
- Auf jeder Karte, sichtbar beim Drüberfahren:
  - **Link kopieren** für genau diese Situation.
  - **Löschen**: Ein zweiter Klick bestätigt.
- **Link kopieren** (unten): kopiert einen Link zur aktuellen Situation. Wer ihn öffnet, sieht genau diesen Stand, inklusive Ablauf, Pfeilen und Notizen.
- **Als Bild**: speichert das Spielfeld als PNG, zum Beispiel für die WhatsApp-Gruppe oder die Videoanalyse. Vom Ablauf ist nur der gerade gezeigte Schritt zu sehen.
- **Link öffnen**: geteilten Link oder Code einfügen und öffnen. Noch schneller geht es, wenn du einen kopierten Link einfach irgendwo auf der Seite mit **⌘V** bzw. **Strg+V** einfügst.

Gespeicherte Situationen liegen im Browser auf deinem Gerät. In einem anderen Browser oder auf einem anderen Gerät siehst du sie nicht. Zum Übertragen nimmst du den Link.

## Entwicklermodus

Ganz unten im Panel, im Modus „Ganze Mannschaften“, lässt sich mit Passwort ein Entwicklermodus freischalten. Er enthält Zusatzwerkzeuge, die man für die normale Arbeit nicht braucht:

- Voronoi-Zellen nur für Heim oder nur für Gast
- Umkreise und Voronoi-Ecken
- Spitze Dreiecke markieren (unter 20°)
- „Kreise wachsen lassen“: Animation, wie sich die Zellen aus wachsenden Kreisen bilden
- Erklärungen zu Umkreis, Freiraum und spitzem Dreieck

Das Passwort bekommst du von mir. Der Modus bleibt aktiv, bis du auf „Beenden“ klickst.

## Begriffe

- **Voronoi-Zelle**: Jede Stelle gehört dem Spieler, der ihr am nächsten ist. Die Zelle ist der Raum, den er zuerst erreicht.
- **Delaunay-Linie**: verbindet zwei Spieler, deren Zellen sich berühren. Im eigenen Team sind das die kurzen Passwege.
- **Deckungsschatten**: der Bereich hinter einem Verteidiger, vom Ball aus gesehen. Ein Pass dorthin geht durch ihn hindurch.
- **Freiraum**: der größte leere Kreis zwischen drei Gegenspielern.

## Technik

Falls dich interessiert, was unter der Haube steckt:

- Eine einzelne HTML-Datei mit eingebautem [d3-delaunay](https://github.com/d3/d3-delaunay) für die Geometrie. Es gibt keinen Build-Schritt und keinen Server.
- Schriften kommen von Google Fonts. Offline greift die Systemschrift, alles andere funktioniert auch ohne Internet.
- Auf schmalen Bildschirmen, etwa am Handy, dreht sich das Feld ins Hochformat.

## Grundlage

„Das Training mit geometrischen Formen – vornehmlich in Spielformen!“ von Stephan Kerber, Hamburger Fußball-Verband.

---

Viel Spaß damit, Maurice! Wenn dir etwas fehlt, etwas hakt oder du eine Idee hast, sag einfach Bescheid.

Hannes
