# Änderungen

## 3.6.0 – 03.12.2026

* **Licht morgens beim Öffnen der Rollos:** „Licht an“ heißt jetzt *beim
  Öffnen der Rollos (oder Minuten davor)*; mit 0 Minuten geht das Licht
  zusammen mit dem ersten Rollo des Ablaufs an.
* **Neu je Variante: „nur wenn die Sonne noch nicht aufgegangen ist“.** Öffnet
  der Plan erst nach Sonnenaufgang (etwa an schulfreien Tagen), bleibt das
  Licht aus.
* **Licht aus bei Sonnenaufgang gilt auch für von Hand eingeschaltetes
  Licht** – einmal am Vormittag, nur für die Lichter des Ablaufs.
* **Neu je Ablauf: „Morgens bei Licht von Hand: ganz auf“** – angekreuzte
  Rollos gehen ganz auf, wenn morgens vor Sonnenaufgang jemand ein Licht des
  Ablaufs von Hand einschaltet (Steckdose, HA oder Fernbedienung).
* **Neu je Ablauf: „morgens offene Rollos nicht wieder schließen“.** Mit Haken
  zieht „aus“ an der Fernbedienung vormittags kein Rollo mehr zu, das schon
  offen ist. Ohne Haken bleibt alles wie bisher. (Anlass: Ein Rollo, dessen
  Plan erst spät öffnet, ging nach „aus“ am Morgen wieder zu.)
* Alle neuen Einstellungen stehen im Ablauf-Dialog und sind ab Werk aus –
  bestehende Abläufe ändern sich durch das Update nicht.

## 3.5.1 – 22.11.2026

* **Die Rollo-Liste im Weihnachts-Ablauf ist aufgeräumt:** nur die Rollos des
  Ablaufs, nach Zimmer, je Zeile „jetzt x %“, Umschalter *offen | eigene*,
  Zahlenfeld, *jetzt übernehmen* und Entfernen. „Normaler Plan“ ist kein
  Eintrag mehr – das Rollo einfach nicht aufnehmen.
* **„+ Rollo hinzufügen“** bietet nur Rollos an, die noch in keinem anderen
  Ablauf sind; darunter steht, wie viele schon woanders stecken. Dasselbe gilt
  für die Lichtersuche. Doppelte Vergabe lehnt der Planer weiter ab.
* „Alle aktuellen Stellungen übernehmen“ ist ein kleiner Knopf neben der
  Überschrift und erscheint nur, wenn es Rollos mit eigener Stellung gibt.
* Am Handy steht der Name oben, die Bedienung darunter.

## 3.5.0 – 22.11.2026

* **Rollostellung in der Weihnachtszeit frei einstellbar:** je Rollo
  *normaler Plan*, *bleibt offen* oder *eigene Stellung* mit Zahlenfeld
  1–99 % offen statt fester Zehnerschritte.
* **„Aktuelle übernehmen“** trägt die Stellung ein, auf der ein Rollo gerade
  steht – so lässt sich die Wunschstellung von Hand anfahren und dann
  übernehmen. **„Alle aktuellen Stellungen übernehmen“** macht das für den
  ganzen Ablauf.
* Bestehende Stellungen bleiben, wie sie sind.

## 3.4.0 – 22.11.2026

**Fernbedienung für die Weihnachtszeit.**

* Je Ablauf eine Taste für „an“ und eine für „aus“ (beliebige
  `event.`-Entitäten, z. B. ein Matter-Zweifachschalter).
* Kurz „an“: Lichter an, Rollos auf ihre Weihnachtsstellung – nur wenn der
  Plan sie gerade weiter zu hätte. Kurz „aus“: Lichter aus, Rollos zurück zum
  Plan. Lang „aus“: alle Weihnachtslichter aus, alle Rollos zurück zum Plan.
* Ein Druck gilt bis zum nächsten Weihnachts-Schaltpunkt; außerhalb der
  Weihnachtszeit nur die Lichter. Unter *Heute* als VON FERNBEDIENUNG.
* Ohne Tastendruck ändert sich nichts – geprüft gegen 3.3 an Stichtagen.

## 3.3.0 – 20.11.2026

**Weihnachtszeit: Morgen und Abend je nach Schultag.**

* Jeder Ablauf hat einen **Morgen** (Schultag | schulfrei – nach *heute*) und
  einen **Abend** (morgen Schule | morgen frei – nach *morgen*). Schulfrei
  ist zunächst „wie am Schultag“ und lässt sich eigenständig einstellen.
* Je Variante: **Licht an** (kein Licht, Uhrzeit, Sonnenaufgang/-untergang
  oder Dämmerung ± Minuten, x Minuten vor dem Öffnen), **Licht aus**
  (Uhrzeit, Sonnenaufgang ± Minuten, beim Öffnen der Rollos) und **wann die
  Rollos auf ihre Stellung gehen** (normaler Plan, mit dem Licht, Uhrzeit,
  Sonnenereignis). Licht und Rollos sind unabhängig: Das Licht kann zum
  Sonnenaufgang ausgehen, nachdem das Rollo schon offen ist.
* Morgens darf das Rollo vor seinem normalen Öffnen auf die Stellung gehen;
  abends gilt weiter „nur hinauszögern“, außer mit *darf früher schließen*.
* Abläufe aus 3.2 werden übertragen (Sicherung `config-vor-3.3.json`) und tun
  genau dasselbe – geprüft an fünf Stichtagen, Schultag und schulfrei, Rollos
  und Lichter.

## 3.2.0 – 20.11.2026

**Die Weihnachtszeit hat Abläufe.** Das Erdgeschoss leuchtet bis 22:30, die
Kinderzimmer sollen eigene Zeiten haben – jetzt geht beides nebeneinander.

* Unter *Programme › Weihnachtszeit* steht jeder Ablauf als Karte; *+ Ablauf*
  legt einen an: Name, Rollos mit Stellung, Lichter und Steckdosen mit Suche,
  Licht an (Sonnenuntergang, Dämmerung, Uhrzeit), Licht aus – auf Wunsch vor
  freien Tagen anders –, Morgen-Vorlauf.
* Ein Rollo und ein Licht gehören höchstens zu einem Ablauf; was anderswo
  vergeben ist, steht ausgegraut mit dem Namen des Ablaufs da.
* **Darf früher schließen** als ausdrückliche Option je Ablauf, Standard
  aus – ohne sie bleibt es bei „nur hinauszögern“.
* Im Tagesablauf hat jeder Ablauf seine eigene Lichter-Zeile.
* Die bisherige Einstellung wird beim ersten Start zum Ablauf „Erdgeschoss“
  (Sicherung `config-vor-3.2.json`). Geprüft: dieselben Fahrten an fünf Tagen
  zwischen Ende November und Dreikönig, Schultag und schulfrei, alle zehn
  Rollos.

## 3.1.0 – 20.11.2026

**Die erweiterte Ansicht ist aufgelöst** – jede ihrer Funktionen steht jetzt
dort, wo man sie sucht, und nichts mehr ganz unten.

* **Einstellungen als Kacheln:** Rollos und Zimmer, Zeitpläne, Schalter,
  Etagen, Schultage/Urlaub/Fühler, Betrieb, Meldungen und Wächter, Anzeige,
  Protokoll, Selbstauskunft – jeder Abschnitt öffnet sich für sich.
* **Eine Seite je Rollo** (Tipp auf den Namen unter *Heute*): Name, Zimmer,
  Etage, Betriebsart, Zeitplan, Fensterkontakte als Häkchenliste, Hitzeschutz
  mit Himmelsrichtung, Rauchalarm, Urlaub, Endstellungen; Rollo hinzufügen
  und herausnehmen.
* **Schalter im Plan-Editor:** Die Schalter, an denen ein Plan hängt, stehen
  als Bedienelement darüber – „Terrassentür abends schließen: normal / um 24
  Uhr / gar nicht“. Schaltpunkte sind Sätze mit *Ändern*-Dialog;
  Bedingungen („nur wenn …“) lassen sich dort setzen.
* **Schalter-Liste** mit „gilt für …“, Umbenennen und dem technischen Namen
  klein darunter (Entitäten bleiben gleich).
* **Etagen:** Rollos per Auswahl verschieben, sortieren, je Etage ein/aus;
  ein Etagenzeitplan erscheint nur, wenn einer benutzt wird.
* **Rauchalarm unter Programme:** Melder und „diese Rollos öffnen“ als
  Häkchen, Meldewege als kurze Auswahl, Probealarm (nur Meldung).
* Neu: `POST api/schalter/<id>/stand` – einen eigenen Schalter aus der
  Oberfläche umlegen.
* Das Verhalten der Rollos ändert sich nicht; alle Vergleichstests gegen 2.26
  laufen unverändert grün.

## 3.0.1 – 20.11.2026

* **Die Weihnachtszeit zögert das Schließen nur hinaus, sie erzwingt es nie.**
  In 3.0.0 schloss die Terrassentür mit „bleibt offen bis Licht aus“ um 22:30
  – auch auf „24 Uhr“ (eigentlich Mitternacht) und auf „aus“ (eigentlich gar
  nicht). Jetzt geht ein Rollo bei Licht aus dorthin, wo sein Plan es dann
  hätte, und nur, wenn das Programm vorher etwas verändert hat. Die
  Zwischenstellung hebt nur an und senkt nie; morgens kommt sie nur, wenn das
  Rollo sonst weiter zu wäre. Geprüft für alle drei Stellungen der
  Terrassentür. Aufgefallen beim Nachfragen, bevor die Weihnachtszeit
  begonnen hatte.

## 3.0.0 – 20.11.2026

**Eine neue Oberfläche, und die Weihnachtszeit.**

* **Vier Bereiche statt neun Reiter:** *Heute* (was die Rollos tun und
  warum), *Tagesablauf* (je Rollo ein Balken über den Tag, zum Ändern
  antippen), *Programme* (Weihnachtszeit, Urlaub, Hitzeschutz, Rauchalarm) und
  *Einstellungen*. Die Stellung steht überall als „% offen“, am Handy läuft
  nichts mehr seitlich aus dem Bild.
* **Der Zeitplan in Sätzen:** „offen um 06:30 an Schultagen“, „zu bei
  Sonnenuntergang, spätestens 23:00“. Wochentage, Versatz und Bedingungen
  stehen hinter *Erweitert*.
* **Weihnachtszeit als festes Programm:** ab dem 1. Advent bis einschließlich
  6. Januar (jedes Jahr von selbst oder feste Daten), Licht an bei
  Sonnenuntergang, Dämmerung oder Uhrzeit, Licht aus und Rollos zu um 22:30,
  morgens Licht und Zwischenstellung vor dem Öffnen. Beliebige Lichter und
  Steckdosen; je Rollo *normaler Plan*, *bleibt offen* oder eine
  Zwischenstellung. Neuer Schalter `switch.rolloplaner_weihnachtszeit`;
  von Hand geschaltet gilt bis zur nächsten Grenze des Zeitraums.
* **Die Lichter schalten auf der Flanke** und nur, was der Planer selbst
  eingeschaltet hat, wieder aus. Ein nicht erreichbares Licht hält keine
  Rolle auf und wird nachgeholt. Der Trockenlauf schaltet auch keine Lichter.
* **Nichts ändert sich von selbst:** Zeitpläne, Schalter und Gruppen bleiben,
  wie sie sind. Geprüft gegen die eingefrorene Rechnung aus 2.26 mit einer
  echten Anlage – zehn Rollos, Schultag und schulfrei, alle zehn Minuten über
  50 Tage: dieselben Fahrten. Vor dem ersten Start legt der Planer die
  Einrichtung als `config-vor-3.0.json` beiseite.
* **Die bisherige Oberfläche bleibt als erweiterte Ansicht** für eigene
  Schalter, Bedingungen, Gruppen, Kontakte, Rauchmelder und Selbstauskunft.
  Ihr Dialog sitzt jetzt mittig statt oben links.

## 2.26.0 – 08.09.2026

**README mit Bildern, und in beiden Sprachen.** `README.md` ist jetzt
englisch (wie bei den Geschwister-Add-ons), `README.de.md` deutsch – jedes
mit sechs Aufnahmen der eigenen Sprache.

* Die Bilder sind **echt, mit echten Daten**: Die Oberfläche wird lokal gegen
  die abgeholten Antworten des Add-ons gerendert, die Karte gegen die echten
  Entitäten aus Home Assistant. Wie das geht – und welche zwei Fallstricke
  dabei falsch messen lassen – steht in `doku/LIESMICH.md`.
* **Die geteilten Freigabeschalter richten sich nach dem Schnitt der Karte.**
  „Obergeschoss schließen“ stand auch über einer Karte, die nur das
  Wohnzimmer zeigt. Der Planer liefert zu jedem Schalter die Zimmer mit, für
  die er gilt – danach wird jetzt gefiltert.

## 2.25.1 – 08.09.2026

* **Am Anschlag ist die Taste dorthin ausgegraut** – ganz oben gibt es kein
  „auf“ mehr. Ausgegraut und nicht versteckt, damit die Reihe nicht bei jedem
  Endanschlag zusammenrückt. Bei unbekannter Stellung bleiben beide
  bedienbar.
* **Auf, Halt und zu sind eine Spur größer** als Hitzeschutz und Automatik:
  Fahren ist die Hauptsache in dieser Reihe.
* **Der Schieber fuhr bei umgedrehter Zählweise andersherum.** Er zeigt die
  Zählweise des Betrachters, schickte sie aber ungedreht an den Planer – aus
  30 % wurden 70. Die Pfeiltasten waren nie betroffen: Ihre Stellung steht
  schon in der Zählweise von Home Assistant. Gefunden beim Umbau der Tasten,
  nicht im Betrieb.

## 2.25.0 – 08.09.2026

**Der Karteneditor spricht jetzt auch Englisch.** Bisher waren es nur die
Haken – Überschriften, Auswahlen und Erklärtexte standen fest auf Deutsch.

* Die Bausteine dafür lagen seit 2.15 in beiden Tabellen bereit und wurden
  nie abgerufen. Auf Deutsch sah alles richtig aus; deshalb fiel es
  niemandem auf.
* Für die drei Abschnitte, die seither dazugekommen sind – Zimmerwahl,
  Beschriftung, die Zimmer-Auswahl im Kopf – gibt es die Texte jetzt auch.
* **Ein Prüfschritt meldet ab jetzt jeden Baustein, den keiner benutzt.**
  Beim Bauen fiel dabei auf, dass er selbst nichts fand: Sein Muster ließ die
  zweite Sprachtabelle stehen, und damit galt jeder Schlüssel als benutzt.
  Erst nach dieser Korrektur schlug er an – gegengeprüft an zwei von Hand
  wieder eingedeutschten Stellen.

## 2.24.1 – 08.09.2026

* Der Zustand im Kopf („ein Rollo beschattet") meint das ganze Haus. Auf
  einer Karte, die nur ein Zimmer zeigt, las er sich wie eine Aussage über
  dieses Zimmer – und war dann falsch, obwohl der Satz stimmte. Er steht
  jetzt nur noch da, wo die Karte auch alles zeigt; der Titel bleibt.

## 2.24.0 – 08.09.2026

**Handbuch und README auf den Stand gebracht.** Die Karte hat in den letzten
Fassungen einiges dazubekommen; die Anleitung hinkte hinterher.

* Der Karteneditor steht jetzt vollständig im Handbuch – als Tabelle, die
  jeden Haken seinem YAML-Schlüssel gegenüberstellt. Vorher waren nur vier
  der sechzehn Einstellungen beschrieben.
* **Die beiden Schnitte auseinandergehalten:** `gruppen` schneidet nach der
  Obergruppe, `nur_zimmer` nach dem Zimmer am Rollo. Für eine Karte je Zimmer
  ist der zweite gemeint.
* **Warum ein Rand gestrichelt ist**, steht jetzt da – und dass Schalter und
  Betriebsart zwei verschiedene Dinge sind: Der eine sagt, *ob* der Planer
  fahren darf, die andere, *was* er dann täte. Ein Rollo auf „nur von Hand“
  rührt sich auch mit eingeschalteter Automatik nicht.
* Die neuen Symbole erklärt: Sonne für den Hitzeschutz, Kalender für die
  Automatik – und warum die alten weichen mussten.
* Das README nennt den schlanken Zuschnitt und die eigene Beschriftung.

## 2.23.0 – 08.09.2026

**Die schlanke Zeile steht jetzt auf festen Spalten.** Vorher fluchtete
nichts: Das Türbild ist schmaler als das Fensterbild (30 gegen 46 Pixel), und
„100 %“ ist breiter als „0 %“ – alles dahinter rutschte mit, und die Tasten
bildeten keine Spalte mehr.

* Bild in einer Schachtel fester Breite, mittig – der Unterschied zwischen
  Fenster und Tür bleibt sichtbar, ohne die Spalte zu verschieben.
* Die Stellung rechtsbündig mit Ziffern gleicher Breite.
* Die Tasten mit fester Kantenlänge statt Mindestmaß: Ein breiteres Zeichen
  machte die Taste sonst breiter.
* **Auch „Automatik aus“ fällt als Schild weg** – der durchgestrichene
  Kalender in derselben Zeile sagt es, und der gestrichelte Rand dazu.
* **Sonnenzeiten und Außentemperatur sind einzeln abschaltbar**, getrennt von
  der Kopfzeile: Sie gelten fürs ganze Haus und drängen in einer schmalen
  Karte den Titel weg.

## 2.22.1 – 08.09.2026

* In der schlanken Zeile fällt das Schild „Hitzeschutz“ weg – die Sonne
  daneben steht ohnehin für dieses Rollo. Dass gerade wirklich beschattet
  wird und nicht nur der Schalter an ist, sagt jetzt ihr Hinweistext. Die
  anderen Zustände bleiben stehen: Für „Handbetrieb“ oder „Fenster offen“
  gibt es in der Zeile kein zweites Zeichen.

## 2.22.0 – 08.09.2026

* **Eigene Beschriftung je Rollo** im Karteneditor. In einer Karte je Zimmer
  steht das Zimmer schon in der Überschrift – dort reicht „Fenster links“
  statt „Wohnzimmer links“. Der Name des Planers bleibt unberührt: Protokoll
  und Meldungen meinen das ganze Haus.
* **Zwei Symbole ausgetauscht.** `mdi:sun-thermometer` ist eine Sonne *und*
  ein Thermometer – bei 19 Pixeln wird daraus ein Fleck. Jetzt eine schlichte
  Sonne. Und `mdi:robot` sagte „Automation“ nur dem, der Home Assistant kennt;
  gemeint ist „dieses Rollo folgt seinem Zeitplan“, also steht dort jetzt ein
  Kalender.

## 2.21.1 – 08.09.2026

* In der schlanken Zeile war die große Stellungszahl nur Platzfresser – sie
  steht direkt neben dem Bild, das dasselbe sagt. Was sie an Breite nahm,
  fehlte dem Namen: Aus „Wohnzimmer rechts“ wurde „Wohnzimm…“. Zahl und
  Tasten sind dort jetzt etwas kleiner, der Name bekommt den Rest.

## 2.21.0 – 08.09.2026

**Eine Karte je Zimmer.** Bisher ließ sich die Karte nur nach Obergruppe
schneiden – also nach Etage. Für eine kleine Karte neben einer Zimmerkarte
ist das zu grob.

* **Welche Zimmer** im Karteneditor: Haken je Zimmer, gefüllt aus dem, was
  an den Rollos steht. Alle angehakt heißt keine Einschränkung – sonst
  sperrte die gespeicherte Liste jedes neue Zimmer aus.
* Zusammen mit *schlank* und ohne Kopfzeile wird daraus genau das: eine
  Karte je Zimmer, eine Zeile je Rollo, mit *auf · Halt · zu*, Hitzeschutz
  und Automatik.
* Geschnitten wird nach dem Zimmer **am Rollo**, nicht nach der Obergruppe;
  beide Schnitte lassen sich kombinieren.

## 2.20.0 – 08.09.2026

**Ein schlanker Zuschnitt der Karte.** Gedacht als kleine zweite Karte neben
einer Zimmerkarte: schalten, ohne zu lesen.

* **Schlank** legt jedes Rollo in *eine* Zeile – Bild, Name, Stellung, dann
  *auf · Halt · zu*, Hitzeschutz und Automatik. Keine Begründung, kein
  Fahrplan, kein Schieber; sonst wäre es keine Zeile mehr.
* **Kopfzeile abschaltbar.** Titel, Sonnenzeiten und Außentemperatur stehen
  neben einer Zimmerkarte ohnehin schon woanders und sind dort nur Höhe.
* Beides steht im Karteneditor, beides ist aus in der Vorgabe: Das gewohnte
  Bild bleibt, wie es war.
* Die Tasten der schlanken Zeile sind dieselben wie in der großen Kachel und
  keine zweite Fassung – die liefe auseinander, sobald eine Taste dazukommt.

## 2.19.1 – 08.09.2026

**Der Hitzeschutz-Knopf an der Kachel war nie zu sehen.** Den Schalter je
Rollo gibt es seit 2.12.0, in der Karte fehlte er trotzdem an *jeder* Kachel –
und nichts wies darauf hin.

* Die Bedingung für den Knopf hing an der Himmelsrichtung. Die stand aber nur
  am Hitzeschutz-Schalter, nicht am Sensor, den die Karte liest. Also war die
  Bedingung überall falsch. Der Sensor führt sie jetzt mit.
* Der Schalter selbst bekommt endlich seinen Attributweg – bisher wurde die
  Himmelsrichtung zwar veröffentlicht, aber von niemandem gelesen.
* **Steht der Hitzeschutz insgesamt aus**, ist der Knopf an der Kachel jetzt
  gedämpft und sagt beim Darüberfahren, warum. Vorher hätte man ihn gedrückt,
  nichts wäre passiert, und man hätte den Fehler beim Rollo gesucht.
* **Ein Wächter im Prüflauf** vergleicht, was die Karte am Sensor abfragt, mit
  dem, was der Planer veröffentlicht. Genau diese Lücke war unsichtbar: kein
  Fehler, kein Protokolleintrag, es fehlte einfach.

## 2.19.0 – 04.09.2026

**Ein eigenes Bild.** Bisher stand das Add-on im Store mit dem grauen
Platzhalter da – zwischen den anderen war es nur am Namen zu finden.

* `icon.png` (128×128) und `logo.png` (250×100). Das Motiv: ein Rollladen,
  halb heruntergelassen, dahinter die Sonne – die beiden Dinge, um die es
  geht.
* Dieselbe Farbwelt wie beim Heizungsplaner, damit die beiden als Geschwister
  zu erkennen sind: derselbe dunkle Grund, dieselbe Schrift, dasselbe Muster
  aus Name und drei Stichworten. Unterscheiden lassen sie sich trotzdem auf
  einen Blick – oranger Heizkörper gegen grauen Panzer.
* Die Quellen liegen als SVG unter `doku/`, samt Anleitung zum Neuerzeugen.

## 2.18.0 – 03.09.2026

**Halt und Schieber jetzt auch in der Karte** – dort, wo im Flur wirklich
bedient wird.

* Die Tastenreihe heißt **auf · Halt · zu**, der Halt in der Mitte wie auf
  jedem Handsender. Darunter ein **Schieber**, der mit der Textskala
  mitwächst: Aus anderthalb Metern bedient man ihn mit dem Daumen.
* **Im Karteneditor abschaltbar** (*Schieber für die Zwischenstellungen*) – er
  kostet eine Zeile Höhe, und wer die Karte nur zum Nachsehen aufhängt, will
  sie nicht ausgeben.
* **Gefahren wird beim Loslassen.** Solange jemand zieht – und fünfzehn
  Sekunden danach –, zeichnet sich die Karte nicht neu; was in der Zeit
  ankam, holt sie anschließend von selbst nach.
* **Die große Zahl sagt jetzt, wo das Rollo steht**, nicht mehr, wohin der
  Planer es schickt. Nach einem Halt gehen beide auseinander, und dann ist die
  wahre Stellung die gesuchte Auskunft. Das Ziel steht darunter: *Plan: zu* –
  aber nur, wenn es mehr als sechs Prozentpunkte abweicht. Der Sensor selbst
  führt unverändert das Ziel; die Stellung steht in seinem Attribut `ist`.
* **Ein Wächter mehr:** Beim Einbauen hatte ich `titel.auf` ein zweites Mal
  vergeben – JavaScript nimmt stillschweigend den letzten, und in der Karte
  stand plötzlich „öffnen“ statt „ganz auffahren“. Der Prüflauf sieht das nun
  auch für die Karte; für die Oberfläche gab es den Wächter schon.

## 2.17.0 – 03.09.2026

**Halt und Schieber in der Übersicht.** Bisher gab es dort nur ganz auf und
ganz zu.

* **Halt** zwischen *auf* und *zu* – dort, wo er auf jedem Handsender sitzt.
  Er zählt als Handbetrieb, denn wo das Rollo danach steht, weiß der Planer
  nicht: Der Antrieb meldet seine Stellung erst, wenn er steht. Ein Ziel zu
  erfinden wäre der schlimmere Weg.
* **Ein Schieber** für alles zwischen auf und zu. Gefahren wird beim
  Loslassen, nicht bei jedem Zwischenwert – sonst ruckte der Antrieb und das
  Protokoll stünde voll. Solange man zieht, zeichnet sich die Übersicht nicht
  neu; ein Schieber, den es einem unter dem Finger wegreißt, ist unbedienbar.
* **Beides nur, wo der Antrieb es kann.** Ein Rollladen ohne Zwischenstellung
  bekommt keinen Schieber, einer ohne `stop_cover` keinen Halt.
* Die umgedrehte Zählweise gilt auch hier: Der Schieber zeigt, was angezeigt
  werden soll, und schickt, was Home Assistant versteht.
* Auch die zwei Protokolltexte des Handbetriebs sprechen jetzt beide Sprachen.

## 2.16.1 – 03.09.2026

* `backend/version.py` hinkte hinterher: Das Add-on meldete beim Start weiter
  2.15.0, während es längst die neue Oberfläche fuhr. Genau daran sucht man
  einen Fehler zuerst – und findet keinen.
* Ein Wächter im Prüflauf hält `config.yaml`, `version.py` und die Karte auf
  derselben Nummer.

## 2.16.0 – 03.09.2026

**Auch die Oberfläche des Add-ons spricht jetzt Englisch.** In 2.15.0 sprachen
Planer und Karte zwei Sprachen, die Einrichtung dagegen nur Deutsch – also
ausgerechnet die Stelle, an der man die Sprache einstellt.

* **Alle acht Reiter übersetzt**, samt der langen Erklärtexte, der Dialoge für
  Rollo und Zeitplan, aller Rückfragen und aller Meldungen. Die Oberfläche
  folgt derselben Einstellung wie der Planer.
* **Wochentage, Himmelsrichtungen, Auslöser und Fensterarten** stehen nicht
  mehr als feste Listen im Kopf der Datei, sondern werden bei jedem Zeichnen
  gebaut. Sonst wäre die Sprache dort festgelegt, bevor der Planer sie
  überhaupt gemeldet hat.
* **Einzahl statt „1 covers shaded"**: Steht neben einem Schlüssel einer mit
  `_1`, gilt der bei genau einem Stück – in Planer und Oberfläche.
* Auch die zwei deutschen Sätze aus der Übernahme alter Automationen
  („kein Zeit- oder Sonnenauslöser") sprechen jetzt beide Sprachen.
* Die Uhrzeiten stehen in beiden Sprachen 24-stündig: „7:30 PM" neben einem
  Zeitplan, der in 19:30 gedacht ist, liest sich falsch.
* **Drei neue Wächter im Prüflauf**: beide Tabellen dieselben Schlüssel und
  Platzhalter, kein Schlüssel doppelt vergeben, kein benutzter Schlüssel ohne
  Eintrag. Der doppelte Eintrag ist der heimtückische Fall – JavaScript nimmt
  stillschweigend den letzten.

## 2.15.0 – 28.08.2026

**Der Planer spricht Deutsch und Englisch.**

* **Die Karte folgt dem Betrachter** (`hass.locale.language`): Auf dem
  Wandtablett steht Deutsch, ein englischsprachiger Gast sieht dieselbe Karte
  auf Englisch. Niemand muss etwas umstellen.
* **Das Add-on folgt Home Assistant** oder der neuen Einstellung
  *Einstellungen → Sprache*. Danach richtet sich Protokoll und die Meldung bei
  Rauchalarm.
* **Der Planer liefert seine Begründungen in jeder Sprache mit.** Ohne das
  stünde in einer englischen Karte ein deutscher Satz – der erste Anlauf sah
  genau so aus („since 19:55: zu um Sonnenuntergang"), und halb übersetzt ist
  schlechter als gar nicht.

Der schwierige Teil war nicht die Menge, sondern der Satzbau: „zu um
Sonnenuntergang, spätestens 22:00 wenn morgen schulfrei ist" heißt auf Englisch
„closed at sunset, no later than 22:00 when tomorrow is a day off" – andere
Wortstellung, andere Fügung. Deshalb steht je Sprache die ganze Vorlage da,
nicht eine Wörterliste.

Gebaut ohne `gettext`: Die Texte stehen als Tabelle je Sprache, damit eine
dritte Sprache **nur eine Tabelle** ist – keine Werkzeugkette, keine
`.po`-Dateien, kein Übersetzungslauf beim Bauen. Deutsch ist die Rückfallebene;
fehlt ein Schlüssel, kommt der deutsche Text und nie der nackte Schlüssel.
Drei Tests wachen darüber, dass die Tabellen dieselben Schlüssel und dieselben
Platzhalter führen – die zwei Fehler, die man sonst erst bemerkt, wenn jemand
die Sprache spricht.

**Die Oberfläche des Add-ons ist noch deutsch** – sie folgt als Nächstes.

## 2.14.0 – 28.08.2026

**Handbuch und README auf den Stand gebracht.** Kein neues Verhalten, aber die
Beschreibung stimmte an mehreren Stellen nicht mehr mit dem überein, was das
Add-on tut.

* **Das Handbuch war durcheinandergeraten.** Fünf Abschnitte über die Karte –
  Bedienung mit dem Finger, Zimmer, Schriftgröße, Einstellen ohne YAML, und was
  „Automatik aus" bedeutet – standen **vor** der Überschrift *Die Karte* und
  hingen damit unter *Entitäten*. Ein Nebenschaden der vielen Einschübe der
  letzten Tage.
* Die **Entitätentabelle** war unvollständig: Es fehlten der Hitzeschutz je
  Rollo und der Trockenlauf-Melder. Dazu ein Absatz darüber, dass eine
  entity_id einmal beim Anlegen entsteht und **keiner Umbenennung folgt** – der
  Fehler, der gestern einen Schalter von der Karte verschwinden ließ.
* Die **Regelkette** kannte die Obergruppen noch nicht: Rang 3 nennt jetzt auch
  „Gruppe ist aus" und „Freigabeschalter der Gruppe steht auf aus".
* Die **Kartenbeschreibung** beschrieb noch die Raumblöcke von vor 2.12, samt
  der Beispielkonfiguration mit `raeume:`. Jetzt Obergruppen, `gruppen:`,
  `textgroesse:` und `zimmer:`.
* Die **README** war beim Stand von Anfang der Woche stehengeblieben: keine
  Obergruppen, keine Fluchtweg-Freigabe, kein Karteneditor.

## 2.13.2 – 28.08.2026

**Die Zimmer-Zwischenüberschriften rissen kachelgroße Löcher in die Karte.**

Die Überschrift stand als Gitterzelle über alle Spalten im selben Raster wie
die Kacheln – und erbte damit deren Zeilenhöhe, weil `grid-auto-rows:1fr` alle
Zeilen gleich hoch macht. Zwischen „KÜCHE" und der Küchenkachel klaffte eine
ganze Kachelhöhe. Jetzt bekommt jedes Zimmer sein **eigenes** Raster: Die
Kacheln eines Zimmers sind gleich hoch, alle fluchten in denselben Spalten, und
die Überschrift ist so hoch wie eine Überschrift.

**Im Gruppen-Reiter klebte das Auswahlfeld am Rand.** Rechts ist jetzt Luft.

## 2.13.1 – 28.08.2026

**Das Zimmer lässt sich in der Karte wählen.** Neue Option `zimmer`, auch im
Editor: als **Schild** am Namen (Vorgabe, entfällt wo der Name es schon nennt),
als **Zwischenüberschrift** in der Gruppe, oder **gar nicht**. Die
Zwischenüberschrift trennt sauber, kostet aber Platz – jedes Zimmer fängt eine
neue Reihe an.

**Der Gruppen-Reiter war unaufgeräumt.** Das Auswahlfeld „verschieben nach …"
lief über die ganze Breite und zog die Zeile auseinander; ein Feld, das man
selten braucht, soll nicht das Bild bestimmen. Feste Breite, Pfeile daneben,
Trennlinien über die ganze Zeile.

## 2.13.0 – 28.08.2026

**Die Karte lässt sich jetzt in der Oberfläche einstellen, ohne YAML.**

Unter *Karte bearbeiten* steht ein Editor: Überschrift, Schriftgröße, sechs
Schalter für das, was die Karte zeigt, und eine Liste der Gruppen zum An- und
Abhaken **und Sortieren**. Die Reihenfolge dort gilt vor der aus dem Add-on;
hakt man alle an, ohne zu verschieben, folgt die Karte wieder dem Add-on.

Gebaut ohne Fremdbausteine – ein Editor, der `ha-form` oder Lit voraussetzt,
geht kaputt, sobald Home Assistant daran etwas ändert.

* Neue Kartenoption **`gruppen`**: Sie bestimmt zugleich, welche Gruppen
  erscheinen und in welcher Reihenfolge. Der Vorgänger `raeume` gilt weiter.
* **Innerhalb einer Gruppe zählt jetzt der Platz aus dem Add-on.** Wer die
  Rollos im Reiter *Gruppen* sortiert, meint damit die Karte – vorher fiel sie
  aufs Alphabet zurück, und das Sortieren blieb wirkungslos.
* Der Testfall gegen Backticks im Stilblock war zu grob geworden: Er fand den
  `<style>` des Editors statt den der Karte. Er prüft jetzt genau den Block von
  `_stil()` – nachgewiesen, dass er einen echten Fehler weiterhin fängt.

## 2.12.1 – 28.08.2026

**Aus einer Gruppe heraus ließ sich kein Rollo hinzufügen.**

Zuweisen ging nur über den Abschnitt *Noch in keiner Gruppe* weiter unten – und
der verschwand, sobald alle Rollos zugeordnet waren. Wer dann eine neue Gruppe
anlegte, stand vor „Noch kein Rollo in dieser Gruppe" ohne einen Weg, das zu
ändern. Jetzt hat jede Gruppe ein Feld **Rollo in diese Gruppe legen**; steckt
das Rollo schon woanders, steht das dabei und es wird umgehängt statt kopiert.

## 2.12.0 – 27.08.2026

**Obergruppen: eine Ebene über den Rollos, mit eigenem Zeitplan und eigener
Freigabe.**

Bisher war der Zeitplan die heimliche Gruppe – wer wissen wollte, was
zusammengehört, musste nachsehen, welche Rollos auf denselben Plan zeigen. Das
stand nirgends und ging nicht, solange eine Gruppe ohne Plan auskommen soll.

* Eine Gruppe **legt dazu, sie ersetzt nichts**: Jedes Rollo behält seinen
  eigenen Zeitplan. Hat die Gruppe zusätzlich einen, gelten dessen Punkte für
  alle ihre Rollos – wie früher „Rollo schliessen EG" neben den
  Einzelautomationen.
* Die Gruppe trägt den **Freigabeschalter**. Steht er aus, fährt der Planer
  keines ihrer Rollos nach Plan; von Hand und bei Rauchalarm fahren sie weiter.
* Neuer Reiter **Gruppen**: anlegen, benennen, Rollos hineinschieben, beides
  sortieren. Die Reihenfolge dort ist die Reihenfolge in der Karte. Ein Knopf
  macht aus den **Etagen** von Home Assistant einen Vorschlag – ohne
  Gruppenzeitplan, er ändert also kein Verhalten.

**Der Hitzeschutz lässt sich je Rollo schalten**, nicht nur insgesamt: ein
eigener Schalter in Home Assistant und ein Knopf in der Kachel. Der Knopf
erscheint nur, wo eine Himmelsrichtung hinterlegt ist – ohne sie kann der
Hitzeschutz nichts tun.

**Die Karte hat zwei Ebenen und endlich gleich breite Kacheln.** Vorher war
jeder Raum ein Block, und ein Block war so breit, wie er Kacheln hatte: bei
1280 px war die Kachel eines Ein-Rollo-Zimmers 619 px breit, die daneben 413.
Jetzt ist die Obergruppe die Überschrift über die volle Breite, darunter läuft
**ein** Raster – von 400 px bis 1820 px sind alle Kacheln gleich breit und
gleich hoch, ohne Überlauf. Der Raum ist nicht verschwunden, er steht als
Schild an der Kachel, wo der Name ihn nicht schon nennt.

**Ein umbenannter Schalter verschwand von der Karte.** Aus „Erdgeschoss" wurde
„EG öffnen", und er war weg. Die entity_id entsteht **einmal** beim Anlegen aus
dem Namen und ändert sich beim Umbenennen nie – der Anzeigename schon. Das
Add-on rechnete sie jedes Mal aus dem aktuellen Namen zurück und zeigte damit
auf eine Entität, die es nicht gab. Jetzt schlägt es die echte nach, statt sie
zu raten.

## 2.11.0 – 27.08.2026

**Aufgeräumte Wortwahl: „aus" heißt die Automatik, nicht das Rollo.**

An drei Stellen behauptete das Add-on, das Rollo sei abgeschaltet, während in
Wirklichkeit nur seine Automatik aus war. Das Rollo hängt weiter da, meldet
seine Stellung, lässt sich von Hand fahren und geht bei Rauchalarm trotzdem
auf. Wer das liest, sucht nach einem Defekt, den es nicht gibt.

* In der Kachel: *„Rollo ist abgeschaltet"* → **„Automatik für dieses Rollo
  ist aus"**, das Schild *aus* → **Automatik aus**.
* In der Kopfzeile: *„9 von 10 Rollos aktiv"* → **„9 von 10 Rollos mit
  Automatik"** (und „Alle Rollos mit Automatik", wenn keins fehlt).
* Im Add-on am Rollo: *„Rollo ist eingeschaltet"* → **„Automatik für dieses
  Rollo"**, mit einem Satz darunter, was Ausschalten wirklich bedeutet.
* Und die Automatik insgesamt heißt jetzt **„Automatik ist insgesamt aus"**,
  damit sie nicht mit der eines einzelnen Rollos zu verwechseln ist.

**Die Begründung in der Kachel sagt jetzt, wann sie gilt.**

*„zu um Sonnenuntergang, spätestens 22:00 … dann offen um 10:00 Uhr"* las sich
wie eine Folge von zwei Vorhaben – dabei ist das erste längst geschehen und nur
das zweite steht bevor. Jetzt steht dort **„seit 20:09 Uhr: zu um
Sonnenuntergang …"**. Die Uhrzeit ist der Zeitpunkt des geltenden
Schaltpunkts; sie erscheint nur beim Zeitplan, denn „Fenster offen" oder
„Handbetrieb bis 08:00" sind schon von sich aus eindeutig.

## 2.10.0 – 27.08.2026

**Größere Tasten, und „Automatik aus" sieht nicht mehr nach „nicht verfügbar" aus.**

* **Die Pfeiltasten sind jetzt gut 40 px statt 24 px** (34 px mal Textskala,
  wächst also mit der Schrift mit). Am Wandtablett waren sie kaum zu treffen.
  Dazu eine Rückmeldung beim Drücken – auf einem Tablett gibt es kein „hover".
* **Ein Rollo mit abgeschalteter Automatik** bekommt einen gestrichelten Rand
  und das Schild *aus*; gedimmt wird nur noch die Begründung und der nächste
  Schaltpunkt. Vorher lag die halbe Deckkraft über der ganzen Kachel — Stellung,
  Name und Tasten inbegriffen. Das las sich, als wäre das Rollo weg, obwohl es
  sich weiter von Hand fahren lässt.
* In der Fußzeile schrumpft bei Enge jetzt der **Zeitplanname** und nicht mehr
  die **Uhrzeit**: Die Uhrzeit ist die Tatsache, der Name die Beschriftung.

Nachgemessen gegen 2.9.0 von 400 px bis 1820 px: gleiche Kachelhöhen wie vorher,
kein zusätzliches Abschneiden, kein Überlauf.

## 2.9.0 – 27.08.2026

**Die Karte lässt sich größer stellen — und ist es ab jetzt von Haus aus.**

Am Wandtablett im Flur war sie kaum zu lesen. Neue Kartenoption
`textgroesse: klein | normal | gross | riesig` (oder eine Zahl von 0,7 bis
2,5); **Vorgabe ist jetzt „gross" (1,2×)**, *normal* ist die bisherige
Darstellung.

Mitskaliert wird alles: Schrift, Symbole, die Mindestbreite einer Kachel und
die Umbruchschwelle. Sonst wüchse der Text in eine gleich breite Kachel hinein
und jeder zweite Name stünde abgeschnitten da.

**Zwei alte Layoutfehler dabei gefunden**, beide unabhängig von der Schriftgröße:

* **Die Karte kannte kein `box-sizing`.** Rand und Polster einer Kachel kamen
  zur Spaltenbreite hinzu, also stand jede Kachel 24 px über den Kartenrand
  hinaus, sobald die Karte schmal wurde. Ein Schattenbaum erbt keinen Reset von
  der Seite.
* **Die Gitterspalte konnte nicht schrumpfen.** `1fr` heißt `minmax(auto, 1fr)`
  und geht nie unter den Mindestinhalt — die Kachel stand über den Rand hinaus,
  statt ihren Text abzuschneiden. Jetzt `minmax(0, 1fr)`.

Geprüft von 320 px bis 1820 px: kein Überlauf mehr, und ab 480 px sind alle
Kacheln wieder exakt gleich hoch.

## 2.8.0 – 27.08.2026

**Der eigene Melder des Planers zählte als Rauchmelder – der erste Alarm hätte
nie geendet.**

Das Add-on legt über MQTT einen `binary_sensor` „Rollos Rauchsperre" an. Die
Melder-Erkennung geht über den Namen, und in „Rauchsperre" steckt „Rauch": Der
eigene Melder galt als Rauchmelder. Er geht bei Alarm an — und hielt damit den
Alarm am Leben, auch lange nachdem der echte Melder wieder aus war. Der Planer
hätte ab dem ersten Rauchalarm **nie wieder einen Zeitplan ausgeführt**, und
die Fluchtweg-Freigabe hätte weiter nachgefasst. Aufgefallen wäre es erst im
Ernstfall. Eigene Entitäten sind jetzt aus jeder Melder- und Kontaktliste
ausgeschlossen, auch aus einer ausdrücklichen Auswahl.

**Die Meldung sagt jetzt, wo es brennt.**

* **In der Überschrift steht der Ort** – „Rauchalarm: Flur 1.OG" –, denn auf
  einem Sperrbildschirm liest man die erste Zeile und sonst nichts. Genommen
  wird der **Bereich** aus Home Assistant; der sagt mehr als „RM Flur OG
  Alarmstatus" und stimmt auch nach einem Umbenennen noch.
* **Mehrere Melder werden alle genannt**, bis zu vier Orte, danach „und N
  weitere". Vorher waren es stumm die ersten drei.
* **Was schiefging, steht oben**: nicht erreichbar, bleibt zu, ausgenommen –
  und erst dann, was aufgefahren ist. Wer im Ernstfall aufs Telefon sieht, muss
  wissen, welches Fenster zu bleibt, nicht welche neun offen sind.

## 2.7.0 – 27.08.2026

**Der Rauchalarm hat einen eigenen Reiter und einen eigenen Meldeweg.**

* **Eigener Reiter.** Sperre, Fluchtweg-Freigabe, Melder und Meldeweg standen
  als ein Abschnitt unter vielen in den Einstellungen — zwischen Ferienkalender
  und Urlaubssimulation. Für die eine Funktion, die im Ernstfall zählt, ist das
  der falsche Ort. Jetzt steht sie zwischen *Schalter* und *Einstellungen*, mit
  einer **Ampelzeile** ganz oben: Sperre, Freigabe, Trockenlauf, Meldeweg. Rot
  heißt: Hier fährt im Ernstfall nichts, oder es erfährt niemand.
* **Eigener Meldeweg.** Bisher hing die Alarmmeldung am Meldeweg des Wächters.
  Wer den stummschaltet, weil ihn die Hinderniswarnungen nerven, will deswegen
  keinen Brand verschweigen. Ist kein eigener angehakt, gilt weiterhin der des
  Wächters — lieber die falsche Zustellart als gar keine Meldung.
* **Gemeldet wird jetzt jeder Rauchalarm**, auch bei abgeschalteter Freigabe.
  Dann sagt die Nachricht eben, dass kein Rollo aufgefahren ist; das ist die
  wichtigere Auskunft, nicht die unwichtigere.
* **Probemeldung senden.** Der einzige Weg, den Ernstfall vorher einmal zu
  sehen, ohne einen Melder anzuzünden. Gefahren wird dabei nichts.

**Im Protokoll stand bei „von Hand gestellt" die Entitäts-ID statt des Namens.**
Das war keine Schönheitsfrage: Die Kennungen stammen aus dem alten Haus und
zeigen fast alle auf ein anderes Zimmer, als ihr Name sagt —
`cover.finns_rollo` ist das Schlafzimmerfenster, `cover.rollo_terrassentur` die
Schlafzimmer-Balkontür, `cover.lunas_rollo` das Bürorollo. Eine Kennung im
Protokoll war damit keine Auskunft, sondern eine Falschauskunft. Jetzt steht
dort der Anzeigename, und alte Einträge werden beim Anzeigen mit dem heutigen
Namen nachgeschlagen.

## 2.6.0 – 27.08.2026

**Die Ausrichtung ist jetzt eine Gradzahl, keine Auswahl aus acht Richtungen.**

Das Feld *Zeigt nach* war ein Auswahlmenü mit Nord, Nordost, Ost … — und damit
eine Falle: Stand am Rollo ein Wert dazwischen (aus dem Gebäudeumriss gerechnet
etwa 166°), passte keine Option. Das Menü zeigte „unbekannt“, und wer den
Dialog nur öffnete und speicherte, **löschte die Ausrichtung stillschweigend**.

Jetzt steht dort ein Zahlenfeld von 0 bis 359 mit dem Himmelsstrich daneben
(„Zeigt nach (SSO)“). Krumme Werte sind der Normalfall — ein Haus steht selten
genau nach der Himmelsrichtung, und die 22 Grad zwischen Süd und SSO sind am
Nachmittag eine gute Stunde Sonne. In der Rolloliste steht die Richtung
entsprechend als „SSO 166°“ statt nur „Süd“.

Unverändert, aber jetzt in der Anleitung beschrieben: **Wie weit beim Beschatten
zugefahren wird**, steht unter *Einstellungen → Hitzeschutz* für alle Rollos und
im Rollo-Dialog unter *Stellung* für ein einzelnes. Beide folgen der
eingestellten Zählweise.

## 2.5.0 – 27.08.2026

**Die Melder lassen sich jetzt auswählen.** Bisher stand unter *Rauchalarm* nur
der Satz, dass ohne Auswahl alle Melder gelten – auswählen konnte man keine.
Wer den Fluchtweg an bestimmte Melder hängen will, kann das nun.

Keiner angehakt heißt weiterhin **alle**, und das bleibt die Vorgabe: Ein
Melder, den man beim Auswählen übersieht, löst dann trotzdem aus. Wer auswählt,
sollte wissen, warum – ein nicht angehakter Melder schlägt für den Planer
niemals an.

## 2.4.1 – 27.08.2026

**Der Trockenlauf meldete Handbetrieb, den es nicht gab.**

Er schickt keinen Fahrbefehl hinaus – das stimmte und stimmt. Er merkte sich
aber trotzdem ein *Ziel*, als hätte er gefahren. Fünf Minuten später stand das
Rollo woanders als dieses Ziel, und die Handbetriebserkennung schloss daraus,
jemand sei am Schalter gewesen: Der Planer meldete „von Hand gefahren“ für ein
Rollo, das niemand angefasst hat, und legte sich selbst für zwölf Stunden
still. Genau die Auskunft, für die man einen Trockenlauf laufen lässt – *was
täte er jetzt* – war damit verdeckt.

* **Ein Ziel wird nur noch gemerkt, wenn wirklich gefahren wurde.**
* **Im Trockenlauf wird kein Handbetrieb mehr erkannt.** Dort bewegt jedes
  Rollo etwas anderes; die Schlussfolgerung ist dort wertlos. Dasselbe gilt für
  ein Rollo auf *beobachten* – das hatte denselben Fehler.
* Im Add-on-Protokoll heißt es jetzt „*wäre* gefahren“, solange der
  Trockenlauf läuft.

Unverändert richtig: Es geht weiterhin kein Befehl hinaus (auch die
Fluchtweg-Freigabe nicht), das Protokoll führt mit, und beim Ausschalten wird
der Plan sofort durchgesetzt.

## 2.4.0 – 27.08.2026

**Die Fluchtweg-Freigabe: Bei Rauchalarm fährt der Planer jedes Rollo auf.**

Bisher tat er bei Rauch das Richtige, aber nur die Hälfte – er hielt still,
damit eine fremde Automation den Fluchtweg öffnen konnte. Jetzt öffnet er ihn
selbst.

* **Sie steht über allem.** Über der Automatik, über einem abgeschalteten
  Zeitplan, über „nur schließen“, „von Hand“ und „beobachten“. Ein Schlafzimmer
  ohne Zeitplan ist kein Zimmer, aus dem man nicht herauskommen soll. Wer ein
  einzelnes Rollo ausnehmen will – eines vor einem Regal etwa –, schaltet
  *Bei Rauchalarm auffahren* an diesem Rollo ab.
* **Sie fasst nach.** Ein Rollo, das nach der Fahrzeit immer noch zu ist,
  bekommt den Befehl erneut, bis zu dreimal. Danach gilt es als blockiert und
  wird in Ruhe gelassen, statt im Minutentakt gegen ein Hindernis zu fahren.
* **Der Trockenlauf gilt auch hier.** Solange er an ist, wird nur gemeldet.
* **Eine Meldung je Alarm**, nicht je Takt – mit dem, was *nicht* erreichbar
  war, an erster Stelle.
* Neu: `switch.rolloplaner_fluchtweg` und
  `binary_sensor.rolloplaner_fluchtweg_offen`. In der Karte ein vierter Knopf,
  ein Alarmbanner und – falls die Freigabe ausgeschaltet ist – eine Warnung,
  damit ein Fehlgriff nicht bis zum Ernstfall unbemerkt bleibt.

Die Rauchsperre bleibt, was sie war: Sie verhindert, dass ein fälliger
Schaltpunkt den gerade geöffneten Fluchtweg wieder zumacht. Eine eigene
Automation „bei Rauch alle Rollos hoch“ kann jetzt entfallen.

## 2.3.0 – 26.08.2026

**Alle Kacheln sind gleich hoch, und ein Schalter, der an ist, ist grün.**

* **Gleiche Höhe, überall.** Vorher richteten sich die Kacheln nur innerhalb
  ihrer Reihe aneinander aus – ein Rollo mit zwei Schaltern zog seine ganze
  Reihe in die Länge, und in der schmalen Ansicht war jede Kachel wieder
  anders hoch. Jetzt hat jeder Abschnitt seinen festen Platz: die Begründung
  zwei Zeilen, die Schalter eine Reihe, die Fußzeile unten. Auch ein Rollo
  ohne Schalter behält die Zeile – leer, aber vorhanden.
* **Grün heißt an.** Die drei Knöpfe oben (Automatik, Hitzeschutz, Urlaub)
  waren in der Themenfarbe eingefärbt, die Schalter in den Kacheln in Grün.
  Zwei Farben für dieselbe Aussage sind eine zu viel.
* **Schalter stauchen sich, statt umzubrechen.** In einer schmalen Kachel
  schneidet ein Schaltername jetzt ab (der volle steht im Tooltip), statt die
  Kachel wachsen zu lassen.
* **Kürzere Schalternamen.** Trägt ein Rollo zwei Schalter derselben Wirkung,
  stand bisher der ganze Schaltername dabei – in der Kachel „Terrassentür“
  also „schließen: Terrassentür schliessen“. Der Name des Rollos fällt jetzt
  weg, er steht schon in der Überschrift.

## 2.2.0 – 26.08.2026

**Die Karte zeigt wieder Kacheln, auch auf breiten Ansichten.** Die
Zeilendarstellung war ein Umweg: Sie füllte zwar die Breite, aber eine Karte
soll wie eine Karte aussehen. Stattdessen ist jetzt **jeder Raum ein Block**,
und die Blöcke fließen nebeneinander – ein Zimmer mit einem Rollo ist ein
schmaler Block, das Wohnzimmer mit dreien ein breiter. Damit bleibt die
Ordnung nach Räumen sichtbar, ohne dass neben jedem kleinen Raum die halbe
Karte leer bliebe.

**Drei Fehler und eine Unklarheit im Add-on:**

* **Die Knöpfe unter *Schalter* taten nichts.** Beim Umbau auf Fassung 2.0
  sind ihre Handler verlorengegangen – anlegen und speichern war schlicht
  nicht möglich.
* **Im Reiter *Zeitpläne* standen nur die gemeinsamen.** Wer ihn öffnet, sucht
  alle: Jetzt stehen dort auch die Rollos mit eigenem Zeitplan und die ohne –
  mit einem Knopf, der direkt ins Rollo führt.
* **„Auswahl hinzufügen“ erklärte sich nicht.** Der Text sagt jetzt, wozu die
  beiden Arten da sind, und nennt je ein Beispiel aus einer echten Anlage:
  Ein/Aus für „Obergeschoss schließen“, eine Auswahl für „Terrassentür
  schließen“ mit *normal / 24 Uhr / aus*.

## 2.1.2 – 26.08.2026

**Die Stellung fiel rechts aus der Karte heraus.** Die Spalten der
Zeilendarstellung waren mit der Breitenangabe „auto“ gesetzt – und die
schrumpft nicht. Eine Spalte mit langem Inhalt, etwa die Auswahl der
Terrassentür, machte das Raster damit breiter als die Karte selbst. Jetzt darf
jede Spalte schrumpfen, und was nicht passt, wird abgeschnitten statt
überzulaufen.

Die Spalten sind außerdem gleichmäßiger verteilt: Vorher nahm der Text allen
freien Platz und drängte alles Übrige an den rechten Rand.

## 2.1.1 – 26.08.2026

**Rollos ohne Zeitplan standen in Home Assistant als „nicht verfügbar“ da.**
Ihr Sensor bekam den Textwert „unknown“, und damit legt Home Assistant einen
Sensor mit Einheit gar nicht erst an – die Entität blieb leer, obwohl mit dem
Rollo nichts war.

Jetzt zeigt der Sensor in dem Fall, **wo das Rollo steht**. Bei einem Rollo
ohne Plan ist das ohnehin die einzige sinnvolle Auskunft.

**Die Rolloliste im Add-on ist eine Tabelle statt vieler.** Vorher stand über
jedem Raum eine eigene Kopfzeile, und weil jede Tabelle ihre Spalten selbst
ausmisst, sprangen die Spaltenbreiten von Raum zu Raum. Jetzt gibt es eine
Kopfzeile und Raum-Zwischenzeilen.

**Die Zeilendarstellung der Karte fluchtet.** Sie war als Flexbox gebaut, in
der sich der Textteil über den ganzen freien Platz dehnte und alles Übrige an
den rechten Rand drückte – dazwischen klaffte ein Loch von tausend Pixeln.
Jetzt ist es ein Raster mit festen Spalten, in dem nur die Textspalte wächst.
Name und Begründung stehen nebeneinander statt untereinander, was die Zeile
halb so hoch macht.

## 2.1.0 – 26.08.2026

**Die Karte richtet sich nach ihrer Breite.** In einer Ansicht über die volle
Fensterbreite zerfielen zehn Rollos in sechs schmale Spalten mit großen Löchern
dazwischen – jede Kachel quetschte ihren Text in drei Zeilen, während rechts
anderthalbtausend Pixel leer blieben.

Jetzt misst die Karte ihren eigenen Platz:

* **schmal** (eine Dashboard-Spalte) – Kacheln untereinander
* **mittel** (ab 580 px) – zwei nebeneinander
* **breit** (ab 880 px) – eine **Zeile je Rollo** über die ganze Breite

Zeilen sind bei viel Breite das Richtige: Man liest sie von links nach rechts
wie eine Liste, statt sechs Kacheln abzusuchen.

Zwei Dinge, die dabei zu lernen waren: Eine Container-Query fragt immer den
nächsten Vorfahren mit `container-type` – ein Element kann nicht sein eigener
Container sein. Und bei gleicher Spezifität gewinnt in CSS die spätere Regel,
also müssen die Queries **nach** den Grundregeln stehen.

**Neu geprüft**: Ein Testfall wacht jetzt darüber, dass im Stilblock der Karte
kein Backtick steht. Das CSS lebt in einem JavaScript-Template-String; ein
Backtick in einem Kommentar beendet ihn, und die Karte bleibt leer. Beim Bauen
ist mir das dreimal passiert – deshalb steht es jetzt in den Tests und nicht
in einem Merkzettel.

## 2.0.1 – 26.08.2026

**Neue Betriebsart „nur von Hand“.** Nicht jedes Rollo braucht einen Zeitplan –
die beiden im Schlafzimmer etwa fahren nur bei Rauch und im Urlaub, und das ist
so gewollt. Bisher stand dafür dauerhaft eine Warnung da („Kein Schaltpunkt –
dieses Rollo fährt nie“), und in so einer Dauerwarnung geht die eine unter, die
zählt.

Jetzt sagt die Betriebsart, dass es Absicht ist: Der Planer führt das Rollo
weiter mit – Anzeige, Wächter, Rauchsperre, Fahren von Hand über die Karte –
aber er steuert es nicht nach der Uhr. Die Übernahme setzt sie von selbst für
jedes Rollo, zu dem sich keine Automation findet.

## 2.0.0 – 26.08.2026

**Die Steuereinheit ist jetzt das Rollo, nicht der Raum.**

Bis hierher war der Raum die Einheit, und das war von Anfang an falsch: Das
Modell stammte aus den vorhandenen Automationen statt aus der Frage, wie ein
Rollladenplaner aussehen muss. Die Folgen zogen sich durch alles – Luna hat ein
Fenster *und* eine Balkontür, und der Planer konnte sie nicht unterschiedlich
fahren. Für die Terrassentür musste ein Kunstraum „Wohnzimmer – Terrassentür“
erfunden werden, weil sie einem anderen Regime folgt. Ob Fenster oder Tür hing
am Raum, obwohl im Schlafzimmer beides hängt.

Jetzt führt **jedes Rollo seine eigenen Angaben**: was dahintersteckt (Fenster,
Balkontür, Terrassentür, Dachfenster, Haustür), wohin es zeigt, welcher Kontakt
es sperrt, was „offen“ und „zu“ heißen. Und es folgt einem **benannten
Zeitplan**, den sich mehrere Rollos teilen – oder einem eigenen. Ein Zeitplan
gehört keinem Raum, sondern allen, die ihm folgen; jeder hat einen eigenen
Schalter in Home Assistant.

Der **Raum** kommt aus Home Assistant und steuert nichts mehr. Er ordnet die
Anzeige – er ist der Ort, an dem man ein Rollo sucht.

**Die Übernahme sammelt jetzt je Rollo** und fasst erst danach zusammen, was
identisch fährt. Das ist die Reihenfolge, auf die es ankommt: Wer zuerst
gruppiert und dann die Zeiten sucht, muss für jedes Rollo mit eigenem Regime
eine Ausnahme erfinden. Ein gemeinsamer Zeitplan entsteht nur, wenn ihm
mehrere Rollos folgen.

Die Art wird beim Übernehmen aus dem Namen geraten – und der **Anzeigename
gewinnt gegen die entity_id**: In dieser Anlage heißt die Schlafzimmer-
Balkontür `cover.rollo_terrassentur`, weil das Gerät im alten Haus woanders
hing. Der Name wurde gepflegt, die ID nicht.

**Weiteres:**

* Neue Reiter **Rollos** und **Zeitpläne**; die Übersicht ordnet nach Raum.
* Die Selbstauskunft meldet **Türen ohne Kontakt** – an einer Balkontür ist der
  kein Zubehör, sondern der Unterschied zwischen „zu“ und „ausgesperrt“.
* Als „geteilt“ gilt ein Schalter, der über **einen Raum hinaus** wirkt. Dass
  einer beide Rollos in Lunas Zimmer betrifft, überrascht niemanden.
* Die Urlaubssimulation streut je Rollo, nicht je Zeitplan – sonst führen zwei
  Rollos am selben Plan wieder im Gleichtakt.

**Umstieg**: Eine Konfiguration aus 1.x lässt sich nicht weiterverwenden – ein
Raum mit drei Rollos wusste nicht, welches davon eine Terrassentür ist. Sie
wird unter `/data/config-vor-umbau.json` beiseitegelegt; eingerichtet wird neu
über den Reiter *Einrichtung*.

## 1.6.0 – 26.08.2026

**Geteilte Schalter stehen jetzt oben, nicht in jeder Kachel.** „Obergeschoss
schließen“ ist *ein* Schalter für Luna und Nele – in beiden Kacheln sah er aus
wie ein eigener, und wer ihn bei Nele ausschaltete, wunderte sich, warum er bei
Luna auch weg war. Solche Schalter stehen jetzt einmal unter **Gilt für mehrere
Räume**; in der Kachel bleibt nur, was allein diesem Raum gehört.

**Einheitliche Beschriftung.** „den ganzen Raum“ heißt jetzt *alles* und steht
in derselben Reihe wie *öffnen* und *schließen* – es ist derselbe Mechanismus,
nur ein anderer Umfang. Haben zwei Schalter eines Raumes dieselbe Wirkung,
kommt ihr Name dazu, damit man sie auseinanderhalten kann.

**Aufgeräumtes Layout.** Jede Kachel hat jetzt dieselbe Zeilenfolge – Bild,
Name und Stellung; Begründung; Schalter; Fußzeile mit dem nächsten Wechsel und
den Knöpfen. Die Kacheln einer Reihe sind gleich hoch, und die Fußzeile sitzt
unten, statt auf halber Strecke zu hängen. Chips sehen oben und in der Kachel
gleich aus.

**Neu in der Selbstauskunft**: stillgelegte Schaltpunkte. Zeigt die Bedingung
eines Punktes auf einen Schalter, der aus ist und sonst nirgends gebraucht
wird, greift dieser Punkt nie – im Zeitplan sieht man ihm das nicht an.

## 1.5.1 – 26.08.2026

**Die eigenen Schalter standen in Home Assistant auf „unknown“.** Ein
MQTT-Switch erwartet von Haus aus `ON`/`OFF` in Großbuchstaben; der Planer
führt seine Zustände klein. Die Discovery sagt das jetzt dazu.

## 1.5.0 – 26.08.2026

**Der Planer bringt seine Schalter jetzt selbst mit.** Bisher hingen die
Zeitpläne an fremden `input_boolean`- und `input_select`-Helfern – die gab es
in diesem Haus schon. Nach einer Neuinstallation gibt es sie **nicht**, und ein
Zeitplan, der auf eine Entität zeigt, die niemand angelegt hat, schaltet nie.

Unter dem neuen Reiter **Schalter** legt der Planer eigene an und
veröffentlicht sie über MQTT: als `switch.` (an/aus) oder als `select.`
(mehrere Stellungen, etwa *normal / 24 Uhr / aus*). Ihren Stand kennt er
selbst, er überlebt einen Neustart, und ein gelöschter Schalter verschwindet
auch wieder aus Home Assistant.

* Die **Übernahme** legt sie gleich mit an: gleicher Name (ohne die Vorsilben
  „Helfer –“ und „Rollosteuerung –“, aus denen sonst hässliche Entity-IDs
  würden), gleiche Stellungen, übernommener Stand.
* Für eine bestehende Einrichtung gibt es den Knopf **Fremde Helfer ersetzen**.
  Die alten Helfer bleiben liegen – sie werden danach nur nicht mehr gebraucht.
* Zugeordnet wird über die Quell-Entität, nicht über den Namen: Zwei
  verschiedene Helfer können gleich heißen, und die dürfen nicht zu einem
  Schalter verschmelzen. Ein zweiter Durchlauf legt deshalb nichts doppelt an.
* Die ID hängt **nicht** am Namen. Ein umbenannter Schalter behält seine
  Entität, statt als neue aufzutauchen und die alte als Karteileiche
  stehenzulassen.
* Die Selbstauskunft meldet, wenn ein Zeitplan noch an einem fremden Helfer
  hängt – oder ein eigener Schalter nirgends verwendet wird.

Ein Schalter, der noch als Bedingung in Gebrauch ist, lässt sich nicht löschen:
Eine Bedingung auf einen Schalter, den es nicht gibt, trifft nie zu, und der
Schaltpunkt wäre stumm.

## 1.4.0 – 26.08.2026

**Die Prozentangaben lassen sich umdrehen.** Home Assistant zählt 100 % =
offen, Amazon Echo andersherum – wer beides bedient, verrechnet sich sonst
ständig. Der Schalter steht unter *Einstellungen → Betrieb*.

Umgedreht wird nur, was **angezeigt und eingegeben** wird. Gespeichert bleibt
alles in der Zählweise von Home Assistant; sonst stünde nach jedem Umschalten
jeder Zeitplan auf dem Kopf. „auf“ und „zu“ bleiben ebenfalls, wie sie sind –
die Wörter hängen nicht an der Zählweise, nur die Zahl dazwischen. Und das
Rollobild folgt der Physik: Wie weit der Panzer heruntersteht, ist eine
Tatsache und keine Frage der Beschriftung.

Der Wert der Raum-Sensoren dreht sich mit, damit die Karte nicht etwas anderes
zeigt als die Entität dahinter. Das Attribut `stellung_ha` behält die Zählweise
von Home Assistant – für Automationen, die eine verlässliche Größe brauchen.

**Die Helfer-Chips sagen jetzt, was sie freigeben.** Vorher stand dort der Name
des Helfers – „Öffnen Nele“, „Obergeschoss schließen“ – und niemand konnte
sehen, wozu die Knöpfe in der Kachel gehören. Jetzt steht davor „gibt frei“ und
auf dem Chip die Wirkung: *öffnen*, *schließen*, *auf und zu* oder *den ganzen
Raum*. Abgeleitet wird sie aus den Schaltpunkten, an denen der Helfer hängt.
Der volle Name steht im Tooltip.

## 1.3.2 – 26.08.2026

**Die Zarge läuft nur noch an drei Seiten**, unten ist sie offen. Genau daran
erkennt man eine Tür: Ein umlaufender Rahmen ist ein Fensterrahmen, und die Tür
wirkte damit wie ein Kasten, der über dem Boden schwebt. Jetzt steht sie auf
der Bodenlinie.

## 1.3.1 – 26.08.2026

**Die Tür sah aus wie ein Kühlschrank.** Ein schmales hohes Rechteck mit einem
Griff an der Seite – da half es nicht, dass die Proportion stimmte. Sie hat
jetzt einen sichtbaren **Flügelrahmen mit Glas darin** und einen kurzen
Drehgriff statt des langen Balkens.

Dazu eine **Bodenlinie** unter beiden Bildern. Sie zeigt, worauf das Ding
steht: Die Tür reicht bis hinunter, das Fenster hängt darüber in der Wand. Das
ist der Unterschied, den man auch bei vierzig Pixeln noch sieht.

## 1.3.0 – 26.08.2026

**Keine Fensterkreuze mehr.** Die Sprossen waren bei 40 Pixeln kein Detail,
sondern Unruhe.

**Türen sehen jetzt aus wie Türen.** Ein Rollladen vor einer Balkontür geht bis
zum Boden, einer vor einem Fenster hat eine Brüstung darunter – genau das
zeigen die Bilder. Beide stecken in einer Box gleicher Höhe, damit in einer
Kachelreihe nichts springt; die Tür hat außerdem einen Griff und eine Schwelle.
Nur schmaler zu zeichnen hätte nicht gereicht, das sähe aus wie ein kleineres
Fenster.

Welches Bild ein Raum bekommt, entscheidet die Vorgabe **automatisch nach den
Namen der Rollos** – „Rollo Balkontür Luna“ ist eine Tür, „Rollo Küche“ ein
Fenster. Ein Raum gilt nur dann als Tür, wenn *alle* seine Rollos welche sind:
Luna hat ein Fenster und eine Balkontür, und ein Bild für zwei verschiedene
Dinge zeigt besser den Regelfall. Im Raum-Dialog lässt sich das überstimmen.

## 1.2.0 – 26.08.2026

**Statt des Fortschrittsbalkens ein simuliertes Fensterrollo.** Ein Balken sagt
„65 %“ – aber nicht, ob das Rollo dabei oben oder unten ist. Das Bild zeigt es:
Der Panzer hängt von oben herunter, darunter kommt das Fenster zum Vorschein,
und beim Fahren läuft er sichtbar mit. Die Farben folgen bewusst nicht dem
Farbschema – das ist kein Bedienelement, sondern das Bild eines Gegenstands.

**Die Karte ist jetzt im Kacheldesign** der Add-on-Oberfläche: Raumname und
großer Prozentwert nebeneinander, darunter Begründung, Helfer und der nächste
Wechsel. Die Kacheln richten sich nach der Breite – in einer schmalen
Dashboard-Spalte steht eine je Zeile, in einer breiten mehrere.

Lange Raumnamen brechen um, statt abgeschnitten zu werden:
„Wohnzimmer – Terrassentür“ ist der Name, an dem man die Kachel erkennt,
„Wohnzimmer – …“ ist keiner.

## 1.1.0 – 26.08.2026

Nach dem ersten Blick auf die Karte im echten Dashboard.

**Die Helfer sind jetzt in der Karte bedienbar.** Wo ein Schaltpunkt an einem
`input_boolean` oder `input_select` hängt, erscheint er beim Raum — als Chip
mit Punkt für an/aus, als Auswahlliste bei mehreren Stellungen. Damit lässt
sich die Terrassentür („normal / 24 Uhr / aus“) dort umstellen, wo man ohnehin
hinsieht, statt die Karte zu verlassen und den Helfer anderswo zu suchen.

**Das Aussehen:**

* Die Räume hießen **„Rolloplaner Rollo Büro“** – Home Assistant stellt den
  Gerätenamen voran, und die Karte strich nur „Rollo “ weg.
* Die Begründung enthielt die **Bedingungen als Entity-IDs**
  („… (helfer_rollo_eg_schliessen = on)“). Auf einer Kachel liest sich das wie
  eine Fehlermeldung; sie stehen jetzt nur noch im Raum-Dialog.
* Das Schild **„Zeitplan“** erschien an jedem Raum und verdeckte damit genau
  die Zeile, auf der wirklich „Hitzeschutz“ oder „Handbetrieb“ steht.
* **Keine eigenen Flächen mehr.** Die Raumzeilen hatten einen eigenen
  Hintergrund – in einem hellen Theme ein dunkler Fremdkörper. Jetzt tun es
  Trennlinien, die die Farbe des Themes annehmen. Der Fortschrittsbalken ist
  weg; er sah bei „zu“ aus wie eine zweite Trennlinie.

## 1.0.0 – 26.08.2026

Erste Fassung.

* **Zeitplan je Raum** mit Schaltpunkten nach Uhrzeit, Sonnenaufgang,
  Sonnenuntergang oder Dämmerung. Sonnenauslöser lassen sich mit
  „frühestens“/„spätestens“ einklammern.
* **Geltung** je Schaltpunkt: immer, an Schultagen, an schulfreien Tagen –
  oder danach, ob *morgen* Schule ist.
* **Bedingungen** je Schaltpunkt, für Auswahlhelfer und Freigabeschalter.
* **Hitzeschutz** nach Sonnenrichtung und Außentemperatur, mit Hysterese und
  freiwilligem Raumfühler.
* **Urlaub**: Anwesenheitssimulation mit reproduzierbarem Tagesversatz,
  „alles zu“ oder normaler Plan.
* **Rauchsperre**: Schlägt ein Melder an, wird kein Rollo mehr angefasst.
* **Fenstersperre**: Bei offenem Kontakt wird nicht zugefahren; der
  Schaltpunkt wird nachgeholt, sobald das Fenster zugeht.
* **Handbetrieb** wird erkannt und für eine einstellbare Frist respektiert.
* **Wächter** für stumme Antriebe und für die Hindernismeldungen der
  Rademacher-Gurtwickler.
* **Übernahme** vorhandener Automationen aus `automations.yaml`, mit
  Erkennung von Auslöser-IDs, Zeitklammern und Auswahlhelfern. Rollos mit
  eigenem Schaltmuster bekommen einen eigenen Raum.
* **Selbstauskunft** über fehlende Entitäten, Räume ohne Plan und noch
  laufende Automationen.
* **Lovelace-Karte** liegt im Add-on und wird beim Start selbst eingebunden.
