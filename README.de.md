<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stepwave-dark.svg">
  <img src="stepwave.svg" alt="Stepwave" width="440">
</picture>

Stepwave zeigt Ihnen, ob sich zu Hause etwas bewegt: Es beobachtet, wie stark Ihr WLAN-Signal schwankt. Es gibt keine Kamera und
keine zusätzliche Hardware, ein Mac im WLAN genügt. Es sitzt als kleines Haus in der Menüleiste und kann die Meldung weitergeben:
als Mitteilung, an Ihr Smartphone oder an Home Assistant.

| | |
| --- | --- |
| **Preis** | Kostenlos |
| **Braucht** | macOS 11 oder neuer und [Node.js](https://nodejs.org/) 18.17 oder neuer. Der Download ist etwa 1 MB groß |
| **Von Apple geprüft** | Mit einer Developer ID signiert und notarisiert |
| **Fragt nach** | Keinem Konto und keinem Passwort. Nach der Erlaubnis, Mitteilungen anzuzeigen, sobald Sie Meldungen einschalten |
| **Sendet hinaus** | Nichts, bis Sie eine Adresse für Meldungen oder einen MQTT-Broker eintragen. Keine Cloud, keine Telemetrie |
| **Bemerkt** | Bewegung. Nicht einen Menschen, der still sitzt, nicht, wer es ist, nicht, wie viele es sind |
| **Ist nicht** | Eine Alarmanlage oder ein Mittel, um auf jemanden aufzupassen. Siehe [Grenzen](#grenzen) |

**[Stepwave für den Mac herunterladen](https://github.com/serefkaynak/stepwave-app/releases/latest)** · **[Website](https://serefkaynak.github.io/stepwave-app/de/)**

Dieses Handbuch in anderen Sprachen: [English](README.md) · [Türkçe](README.tr.md) · [Français](README.fr.md) · [日本語](README.ja.md)

![Die Seite während einer Bewegung: eine rote Überschrift, die Signalstärke der letzten zwei Minuten und eine Figur in einem 3D-Modell des Zuhauses](panel.png)

*Die Seite während einer Bewegung, hier mit simulierten Daten. Die Bilder in diesem Handbuch zeigen die englische Version.*

## Installieren

1. Laden Sie `Stepwave-<version>-mac.zip` aus der [neuesten Version](https://github.com/serefkaynak/stepwave-app/releases/latest) herunter.
2. Entpacken Sie die Datei und bewegen Sie **Stepwave** in den Ordner „Programme“.
3. Öffnen Sie Stepwave. macOS fragt einmal, ob Sie eine App aus dem Internet öffnen möchten.
4. Stepwave fragt zuerst, wer noch bei Ihnen wohnt, siehe
   [Die Menschen, mit denen Sie zusammenleben](#die-menschen-mit-denen-sie-zusammenleben). Dann beginnt es zu messen.

Stepwave braucht macOS 11 oder neuer und [Node.js](https://nodejs.org/) 18.17 oder neuer. Es sagt Ihnen, wenn es Node.js nicht findet.

Die App ist signiert und notarisiert, Apple hat sie also auf bekannte Schadsoftware geprüft. Für Windows oder Linux gibt es keinen
Download.

Bisher wurde die App auf einem einzigen MacBook mit Apple Chip und macOS 27 erprobt. Der Teil für Intel-Macs wird mitgebaut, wurde aber
nie ausgeführt, und noch niemand hat die Sprachansagen des Tests im Fenster der App gehört. Wenn auf Ihrem Mac etwas nicht
funktioniert, [eröffnen Sie bitte ein Issue](https://github.com/serefkaynak/stepwave-app/issues) und schreiben Sie, was passiert ist.

## Verwenden

1. **Stellen Sie den Mac an einen festen Platz,** auf einen Tisch und nicht auf Ihren Schoß. Der Weg, den Sie gehen, sollte
   zwischen ihm und dem Router verlaufen. Der Mac muss mit dem WLAN verbunden sein, auch wenn Sie für das Internet ein Kabel
   verwenden.
2. **Gehen Sie 10 Sekunden lang umher.** Die Seite zeigt „Bewegung“, wenn das Signal Sie erfasst. Das funktioniert ein paar
   Sekunden nach dem Start. Wenn nichts geschieht, stellen Sie den Mac um oder verbinden Sie sich mit dem anderen Band des Routers.
3. **Machen Sie den Test (3 Minuten),** um herauszufinden, wie oft Stepwave richtig liegt. Sprachansagen sagen Ihnen, wann Sie
   still stehen und wann Sie gehen sollen. Wenn sich das Gehen nur schwach zeigt, senkt der Test auch die Schwelle. Eine Runde,
   die zu viel Signal verliert, wird wiederholt.
4. **Starten Sie die Aufzeichnung des leeren Zuhauses (30 Minuten),** wenn Sie gehen. Wenn das leere Zuhause Fehlalarme auslöst,
   steigt die Schwelle.

## Die App

<img src="icon.svg" alt="Das Symbol der App: ein Haus mit einem Signal darin" width="96">

Öffnen Sie sie wie jedes andere Programm. Stepwave erscheint im Dock, zeigt die Seite in einem eigenen Fenster und setzt ein
kleines Haus in die Menüleiste.

- **Das Symbol bewegt sich, wenn sich etwas bewegt.** Während einer Bewegung wird das Signal im Haus rot und wächst, im Dock und
  in der Menüleiste. Das Haus ist abgedunkelt, solange Stepwave nichts sagen kann, zum Beispiel während eines Tests.
- **Ein blauer Punkt zeigt, dass es misst.** Solange Messwerte eintreffen, ist der Punkt im Haus in der Menüleiste blau und
  pulsiert. Sind 3 Sekunden lang keine eingetroffen, etwa weil das WLAN ausgeschaltet ist, ist der Punkt schlicht und steht still.
- **Ein Klick auf das Haus öffnet ein Bedienfeld** mit dem, was gerade geschieht, und den Einstellungen, die Sie am häufigsten
  brauchen. Das Fenster kann also geschlossen bleiben.
- **Es kann Meldungen senden,** wenn sich etwas bewegt, siehe [Meldungen](#meldungen). Es sendet keine, bis Sie eine Zeit wählen.
- **Das Schließen des Fensters beendet es nicht.** Stepwave misst weiter. Das Symbol im Dock verschwindet, und das Haus in der
  Menüleiste bleibt. Um das Fenster zurückzuholen, öffnen Sie die App erneut oder klicken Sie im Bedienfeld auf **Stepwave öffnen**.
- **Zum Beenden** drücken Sie ⌘Q oder klicken Sie im Bedienfeld auf **Beenden**.

Wenn der Mac darauf eingestellt ist, Bewegung zu reduzieren (**Systemeinstellungen › Bedienungshilfen › Bewegung**), stehen die
Symbole still und zeigen stattdessen das ganze Signal oder den vollen blauen Punkt.

### Das Bedienfeld

<img src="menu-panel.png" alt="Das Bedienfeld unter dem Haus in der Menüleiste: „Keine Bewegung“, das Signal der letzten zwei Minuten, die letzten Bewegungen und die Einstellungen" width="300">

| Im Bedienfeld | Was es tut |
| --- | --- |
| Die Überschrift und die zwei Kurven | „Bewegung“ oder „Keine Bewegung“ und seit wann, mit der Signalstärke und der Aktivität der letzten zwei Minuten |
| **Letzte Bewegungen** | Die drei letzten Bewegungen, mit ihrem Raum, sobald die Räume bekannt sind |
| **Signalquelle** | Wechselt zwischen den Quellen weiter unten |
| **Empfindlichkeit** | Derselbe Regler wie auf der Seite |
| **Bewegung melden** | Nie, immer oder zwischen den zwei Uhrzeiten, die im Fenster eingestellt sind. Erscheint, sobald Meldungen ein Ziel haben |
| **Leeres Zuhause aufzeichnen (30 Minuten)** | Starten Sie die Aufzeichnung, wenn Sie gehen. Solange sie läuft, steht dort stattdessen **Aufzeichnung stoppen** |
| **Test abbrechen**, **Raumrundgang abbrechen** | Erscheinen stattdessen, solange eines von beiden läuft. Beide werden im Fenster gestartet, weil sie dessen Sprachansagen brauchen |
| **Bei der Anmeldung öffnen** | Startet Stepwave bei jeder Anmeldung am Mac, ohne das Fenster |
| **Stepwave öffnen** | Zeigt das Fenster mit der ganzen Seite |
| **Beenden** | Beendet die Messung und entfernt das Haus |

Das Bedienfeld schließt sich bei einem Klick an eine andere Stelle oder bei einem weiteren Klick auf das Haus. Ein Rechtsklick auf
das Haus öffnet ein kurzes Menü mit **Stepwave öffnen** und **Stepwave beenden**. Das Bedienfeld ist hell oder dunkel wie der Rest
des Mac.

Noch nicht erprobt: Esc zum Schließen des Bedienfelds, das Bedienfeld auf einem zweiten Bildschirm und das Ab- und erneute Anmelden
nach **Bei der Anmeldung öffnen**.

## Meldungen

Unter **Einstellungen** im Fenster legt **Meldungen** fest, wann Stepwave sich von selbst meldet. Es sagt nichts, bis Sie eine
Zeit wählen.

| Einstellung | Was sie tut |
| --- | --- |
| **Bewegung melden** | **Nie**, **Immer** (schalten Sie es ein, wenn Sie gehen, und aus, wenn Sie zurück sind) oder **Jeden Tag zwischen** zwei Uhrzeiten, 23:00 und 07:00 Uhr, sofern Sie sie nicht ändern. Das Bedienfeld hat denselben Schalter |
| **Nur Bewegung, die andauert** | Lässt Bewegung aus, die innerhalb von 5, 10 oder 20 Sekunden vorbei ist. Ein Haustier, das vorbeiläuft, ist oft schneller wieder weg als ein Mensch. Stepwave kann die beiden nicht unterscheiden, das lässt nur weg, was kurz ist, wer immer es war. Die Meldung kommt dann um so viel später |
| **Höchstens eine Meldung** | Alle 1 bis 60 Minuten, alle 10, sofern Sie es nicht ändern. Bewegung dazwischen steht trotzdem im Verlauf |
| **Melden, wenn sich so lange nichts bewegt hat** | Eine Meldung nach 4, 8, 12 oder 18 Stunden ohne Bewegung, zu jeder Tageszeit. Es zählt nur die Zeit, in der Stepwave gemessen hat: nicht, während der Mac im Ruhezustand oder das WLAN aus war |
| **Mitteilungen auf diesem Computer** | Eine Mitteilung von macOS für jede Meldung. macOS fragt einmal, ob Stepwave sie anzeigen darf. Wenn Sie Nein gesagt haben, erlauben Sie es unter **Systemeinstellungen › Mitteilungen › Stepwave** |
| **Und an diese Adresse** | Jede Meldung geht per POST auch an diese Webadresse, siehe unten. Aus, solange sie leer ist |
| **Testmeldung senden** | Sendet sofort eine, um zu prüfen, ob sie ankommt. Die Zeile darunter sagt, wie es gelaufen ist |

Eine Meldung lautet „Bewegung zu Hause“ und sagt, seit wann, oder „Seit 8 Stunden keine Bewegung“ und sagt, wann die letzte
Bewegung war. Mit einem simulierten Signal beginnt sie mit „Simulation“.

Die Meldung über Ruhe kann nicht ersetzen, dass jemand nach einem Menschen sieht. Wer still sitzt oder liegt, entgeht Stepwave.
„Keine Bewegung“ bedeutet deshalb nie „niemand da“ oder „etwas stimmt nicht“, und eine Meldung, die nicht kommt, bedeutet nie,
dass alles in Ordnung ist.

### Auf Ihr Smartphone, über eine Webadresse

Stepwave hat keinen Server und keine App für das Smartphone. Um Ihr Smartphone zu erreichen, übergibt es jede Meldung an eine
Adresse, die Sie wählen, und ein Dienst Ihrer Wahl übernimmt sie von dort. Die Meldung verlässt Ihren Mac in diesem Moment und
geht nur an diese Adresse.

| Dienst | Adresse | Gesendet als |
| --- | --- | --- |
| [ntfy](https://ntfy.sh/) | `https://ntfy.sh/<a topic name that is hard to guess>` | reiner Text |
| Ein Telegram-Bot | `https://api.telegram.org/bot<token>/sendMessage?chat_id=<chat>&text={text}` | beides möglich |
| Home Assistant, Webhook-Auslöser | `http://<home assistant>:8123/api/webhook/<webhook id>` | JSON |

Stepwave setzt die Meldung dort ein, wo in der Adresse `{text}` steht. Als reiner Text ist der Inhalt der Anfrage derselbe Satz.
Als JSON sieht er so aus:

```json
{
  "app": "Stepwave",
  "event": "motion",
  "title": "Motion at home",
  "text": "Motion at home. Since 23:41.",
  "detail": "Since 23:41.",
  "at": "2026-12-25T20:41:07.000Z"
}
```

`event` ist `motion`, `quiet` oder `test`. Wenn Räume eingerichtet sind und ein Rundgang gelungen ist, nennt `room` den
wahrscheinlichsten. Das Beispiel zeigt die englische Fassung: `title`, `text` und `detail` kommen in der Sprache, die in Stepwave
eingestellt ist.

Wer die Adresse kennt, kann mitlesen oder eigene Meldungen senden, behandeln Sie sie also wie ein Passwort. Sie liegt in
`preferences.json`, siehe [Ihre Daten](#ihre-daten).

Bisher erprobt: das Senden als JSON, als reiner Text und mit `{text}` an einen Empfänger auf demselben Mac. Noch nicht erprobt:
ntfy, Telegram und Home Assistant selbst und ob die Mitteilung von macOS wirklich erscheint.

### Home Assistant, über MQTT

Tragen Sie unter **Einstellungen › Home Assistant** die Adresse des MQTT-Brokers ein, den Home Assistant verwendet, zum Beispiel
`mqtt://192.168.1.10`, oder `mqtts://` für einen Broker, der TLS spricht, mit Benutzername und Passwort, falls er danach fragt.
Stepwave erscheint dann von selbst in Home Assistant, als Gerät namens **Stepwave** mit einem Bewegungssensor.

| Topic | Sagt |
| --- | --- |
| `stepwave/<id>/motion` | `ON` während einer Bewegung, sonst `OFF` |
| `stepwave/<id>/available` | `online`, solange Stepwave misst. `offline`, solange es nichts sagen kann (keine Messwerte, ein Test läuft) oder nicht läuft, damit eine Automatisierung Stille nicht für Ruhe hält |
| `homeassistant/binary_sensor/stepwave_<id>/motion/config` | Was Home Assistant braucht, um den Sensor von selbst einzurichten |

`<id>` wird einmal für Ihre Kopie von Stepwave erzeugt. **Einstellungen** zeigt beide Topics, sodass auch jedes andere Programm,
das MQTT spricht, sie verwenden kann. Alle drei behält der Broker, damit jeder, der sich später verbindet, den aktuellen Zustand
erfährt.

Die Zeile unter dem Formular sagt, ob der Broker die Verbindung angenommen hat, und wenn nicht, warum. Geht sie verloren, versucht
Stepwave es von selbst erneut. Das Passwort liegt in `preferences.json`, lesbar nur für Ihren Benutzer, und wird nie wieder
angezeigt.

Bisher erprobt: mit einem Mosquitto-Broker auf demselben Mac, mit und ohne Passwort. Nicht erprobt: Home Assistant selbst und ein
Broker mit TLS.

## Sprache

Stepwave spricht Englisch, Türkisch, Deutsch, Französisch und Japanisch. Es folgt der Sprache Ihres Mac. So wählen Sie eine andere:

- **Einstellungen › Sprache** im Fenster ändert die Seite, das Bedienfeld, die Meldungen und die Stimme des Tests.
- Die Menüs der App selbst folgen macOS: **Systemeinstellungen › Allgemein › Sprache & Region › Apps** legt eine Sprache nur für
  Stepwave fest.

Die Übersetzungen wurden maschinell erstellt und noch nicht von Muttersprachlern geprüft. Wenn sich etwas falsch liest,
[eröffnen Sie bitte ein Issue](https://github.com/serefkaynak/stepwave-app/issues). Die Sprachansagen verwenden die Stimme, die
macOS für diese Sprache hat. Noch nicht erprobt: die Ansagen in einer anderen Sprache als Englisch.

## Signalquellen

Die Quelle wählen Sie unter **Einstellungen** im Fenster oder im Bedienfeld. Jede Quelle behält ihren eigenen Test, ihre eigenen
Einstellungen und ihren eigenen Verlauf.

| Quelle | Misst mit | Bisher erprobt |
| --- | --- | --- |
| **Mac, bleibt im WLAN** | Der WLAN-Verbindung des Mac. Das WLAN funktioniert weiter | Zu Hause auf einem MacBook |
| **Cisco AP**, experimentell | Einem Cisco Access Point im Sniffer-Modus, siehe unten | Nur mit einem Ersatz für den Access Point |
| **Mac, Mithörmodus**, experimentell | Funktioniert aus der App noch nicht: macOS fragt nach einem Passwort, für das die App keinen Platz hat | |

Die experimentellen Quellen sind verborgen, bis Sie unter **Einstellungen** das Häkchen bei **Experimentelle Quellen anzeigen**
setzen. Sie hören jedes Gerät auf dem WLAN-Kanal mit, auch die anderer Leute, und wurden weit weniger erprobt. Verwenden Sie sie
nur in Ihrem eigenen Netzwerk und sagen Sie es den Menschen, deren Geräte darin sind. In einem Netzwerk mitzuhören, das nicht
Ihres ist, verstößt in vielen Ländern gegen das Gesetz.

## Räume in 3D, mit einem Cisco Access Point

**Experimentell.** In welchem Raum die Bewegung ist, wurde bisher nur in einer Simulation geprüft. Nehmen Sie es als Vermutung.

Die eigene Verbindung des Mac ist ein einziges Signal: das zwischen dem Mac und dem Router. Ein Access Point im Sniffer-Modus
misst jedes Paket, das auf dem Kanal zu hören ist. Jedes Gerät, das an seinem Platz bleibt (Router, Fernseher, Kamera, Drucker),
wird zu einer eigenen Funkstrecke, die den Weg zwischen ihm und dem Access Point beobachtet. Smartphones, Uhren und Laptops
verwenden zufällige Adressen und werden übersprungen. Zusammengenommen zeigen diese Funkstrecken, in welchem Raum die Bewegung ist.

Ein Mithörer hört die Pakete aller auf diesem Kanal, auch die von Nachbarn und Gästen. Stepwave liest nur, wie stark jedes Paket
war, und sieht nie hinein, aber das ist keine Erlaubnis: Verwenden Sie es nur in Ihrem eigenen Netzwerk.

Das funktioniert mit Access Points wie dem C9130AX hinter einem Catalyst 9800 oder einem AireOS WLC. **Ein eingebetteter WLC (EWC)
funktioniert nicht.** Wenn der WLC in einem Access Point läuft (auf seiner Seite steht „Embedded Wireless Controller“),
unterstützt Cisco den Sniffer-Modus nicht. **Verwenden Sie einen Access Point, den Sie übrig haben,** denn mit einem im
Sniffer-Modus kann sich niemand verbinden.

1. **Access Point aufstellen,** entfernt vom Router, sodass die Wege, die Sie gehen, zwischen den beiden verlaufen.
2. **Sniffer-Modus am WLC einschalten.** Verwenden Sie den Kanal Ihres Routers und die IP-Adresse des Mac, auf dem Stepwave
   läuft. Die Seite zeigt diese Adresse. Der WLC muss sie erreichen können.

   Catalyst 9800 (der Access Point meldet sich ein paar Minuten nach dem Wechsel des Modus wieder an):

   ```
   ap name <AP> mode sniffer
   ap name <AP> dot11 5ghz slot 1 sniff <channel> <IP address of the Mac>
   ```

   AireOS (für 2,4 GHz schreiben Sie `802.11b` statt `802.11a`):

   ```
   config ap mode sniffer <AP>
   config ap sniff 802.11a enable <channel> <IP address of the Mac> <AP>
   ```

3. **Cisco AP als Signalquelle wählen.** Sobald Pakete ankommen, füllt sich die Liste „Gehörte Geräte“.
4. **Räume anordnen.** Benennen Sie bis zu 6 Räume und ziehen Sie sie an ihren Platz. Der Plan dient nur dem Bild.
5. **Raumrundgang starten (etwa 5 Minuten).** Sprachansagen schicken Sie von Raum zu Raum, mehrmals hintereinander. Jeder Besuch
   wird dann von einem Modell beurteilt, das ihn nicht gesehen hat. Nur wenn es den richtigen Raum weit öfter wählt, als Raten
   es täte, erscheint eine Figur.

Von da an steht die Figur im wahrscheinlichsten Raum, die Böden zeigen, wie wahrscheinlich jeder Raum ist, und die Liste der
Bewegungen nennt den Raum. Gut zu wissen:

- **Die Figur ist kein Bild von Ihnen.** Ihre Schritte sind Dekoration. Die Signalstärke zeigt weder die genaue Stelle noch die
  Körperhaltung.
- Bewegen sich mehrere Menschen, zeigt sie den aktivsten Ort. Ein Raumwechsel zeigt sich nach etwa 5 Sekunden.
- Es braucht Geräte, die in verschiedenen Räumen an ihrem Platz bleiben: Fernseher, Lautsprecher, smarte Steckdosen, Kameras.
  Vier oder mehr sind ein guter Anfang.
- Wiederholen Sie den Raumrundgang, nachdem Sie den Access Point, große Möbel oder eines dieser Geräte umgestellt haben.
- Bisher wurde das nur an simulierten Wohnungen mit Wänden und Reflexionen geprüft, nicht in einer echten. Das Ergebnis Ihres
  eigenen Rundgangs ist die Zahl, die zählt.

Wenn Sie fertig sind, stellen Sie den Access Point zurück in den Modus `local` (`ap name <AP> mode local` oder
`config ap mode local <AP>`).

Wenn keine Pakete ankommen: Ist UDP 5000 vom WLC zum Mac offen, blockiert die Firewall node, verwendet ein anderes Programm diesen
Port?

## Wie es entscheidet

Das Signal wird 10-mal pro Sekunde gelesen. Jede halbe Sekunde misst Stepwave, wie weit es in den letzten 8 Sekunden geschwankt
hat, in dB. Die Messwerte werden zuerst über eine halbe Sekunde gemittelt, weil Karten zwischen zwei benachbarten Werten flackern,
auch wenn sich nichts bewegt.

Dieses Schwanken wird mit dem Ruhepegel verglichen: dem ruhigsten Zehntel der letzten 30 Minuten. 1× ist Ruhe. Bei 3× meldet die
Seite Bewegung (bei 2× mit einem Access Point), und nach 10 ruhigen Sekunden endet die Bewegung. Der Ruhepegel wird gelernt,
während Stepwave läuft. Deshalb braucht es keinen Test, kommt damit zurecht, wenn sich von Anfang an jemand bewegt, und passt sich
an, wenn der Mac oder ein Gerät umgestellt wird.

Mit einem Access Point geschieht das für jedes Gerät getrennt. Ein Mensch ist zu einer Zeit an einem Ort, deshalb fasst der Wert
die 3 aktivsten Funkstrecken zusammen.

Der Test schaltet nichts aus. Er vergleicht 4 Stehrunden mit 4 Gehrunden und beurteilt jedes Rundenpaar mit einer Schwelle, die
ohne dieses Paar gewählt wurde. Eine gestörte Runde verdirbt ihn nicht.

## Grenzen

- Es erkennt Bewegung, nicht Anwesenheit. Wer still sitzt oder schläft, ist unsichtbar.
- Es kann nicht sagen, wie viele Menschen da sind oder wer sie sind, und es kann einen Menschen nicht von einem Haustier
  unterscheiden.
- Ihm entgeht Bewegung. Was abseits der Linie zwischen dem Mac und dem Router geschieht, verändert das Signal am wenigsten und
  bleibt als Erstes unbemerkt.
- Haustiere, Ventilatoren und Vorhänge können Fehlalarme auslösen. Ebenso, wer am Mac sitzt: Bewegung direkt daneben zählt am
  meisten. Am besten funktioniert es auf einem Mac, der an einem Platz bleibt und den niemand benutzt.
- Wände halten es nicht auf. Bewegung im Nebenraum oder bei den Nachbarn kann auftauchen. Verringern Sie in dem Fall die
  Empfindlichkeit.
- Die üblichen Schwellen stützen sich bisher auf wenige Belege: 3× auf Aufzeichnungen aus einem Zuhause und einem Büro, 2× auf
  simulierte Wohnungen.
- macOS meldet das Signal der Verbindung grob, in Schritten von 1 dB, und manche Karten aktualisieren es selten. Auf manchen Macs
  funktioniert das gar nicht. Der Test ist dazu da, das herauszufinden.
- Es ist keine Alarmanlage, und es passt auf niemanden auf. Verlassen Sie sich nicht darauf, dass es einen Einbrecher bemerkt oder
  über einen Menschen wacht, der Pflege braucht.
- Es misst nur, solange der Mac wach und im WLAN ist.

## Die Menschen, mit denen Sie zusammenleben

Stepwave sagt etwas über alle zu Hause aus: wann sie aufstehen, wann sie weg sind, wann sie zurückkommen. Vor seinem ersten Start
fragt es deshalb, wer noch bei Ihnen wohnt.

- **Sagen Sie es ihnen, bevor Sie es einschalten,** und auch allen, die länger bleiben. Es gibt einen
  [Hinweis für sie](https://serefkaynak.github.io/stepwave-app/de/note.html), der sagt, was Stepwave tut und was es nicht kann.
  Unter **Einstellungen** steht derselbe Hinweis zum Kopieren.
- **Verwenden Sie es nicht, um jemanden zu beobachten, der nichts davon weiß.** In vielen Ländern verstößt das gegen das Gesetz,
  und dafür ist Stepwave nicht gedacht.
- Das Haus in der Menüleiste ist auch für sie da. Stepwave hat keine Einstellung, die es verbirgt.
- Die Liste der Bewegungen lässt sich leeren, aber nicht spurlos: Die Seite sagt dann, wann das geschehen ist.

## Ihre Daten

Alles bleibt auf Ihrem Mac, in `~/Library/Application Support/Stepwave`, und die Seite lässt sich nur auf diesem Mac öffnen. Es
gibt kein Konto, keine Cloud und keine Telemetrie: Stepwave hat keinen Server, an den es etwas senden könnte.

Etwas verlässt den Mac erst, wenn Sie ihn selbst verbinden, siehe [Meldungen](#meldungen): jede Meldung an die Webadresse, die Sie
angegeben haben, und der Zustand des Bewegungssensors an Ihren MQTT-Broker. Beide sind leer, bis Sie sie eintragen.

`preferences.json` in diesem Ordner enthält, was Sie für die ganze App gewählt haben: Ihre Antwort zu den Menschen, mit denen Sie
zusammenleben, wann Meldungen gesendet werden, die Webadresse sowie Adresse, Benutzername und Passwort des Brokers. Nur Ihr
Benutzer kann die Datei lesen.

Jede Quelle hat dort ihren eigenen Ordner:

| Datei | Inhalt |
| --- | --- |
| `settings.json` | Testergebnis, Ruhepegel, Empfindlichkeit, Ihre Räume und deren Muster |
| `events.jsonl` | Beginn, Ende, höchste Aktivität und wahrscheinlichster Raum jeder Bewegung |
| `trace/` | 10-Sekunden-Zusammenfassungen für den 24-Stunden-Verlauf |
| `tests/` | Rohmesswerte der Tests und Raumrundgänge. Dateien, die mit `failed` beginnen, zeigen, warum einer nicht abgeschlossen werden konnte |
| `key.txt` | Zufälliger Schlüssel, der Geräteadressen unkenntlich macht |

Mit einem Access Point sieht Stepwave nie in Pakete hinein. Geräteadressen und Netzwerknamen erscheinen nur auf der Seite. Die
Dateien enthalten Kennungen, die mit dem Schlüssel unkenntlich gemacht wurden.

Was die App zu berichten hat, während sie läuft, geht nach `~/Library/Logs/Stepwave.log`.

## Entfernen

1. Schalten Sie im Bedienfeld **Bei der Anmeldung öffnen** aus, falls Sie es eingeschaltet haben. Das entfernt
   `~/Library/LaunchAgents/io.github.serefkaynak.stepwave.plist`.
2. Beenden Sie Stepwave und bewegen Sie es aus „Programme“ in den Papierkorb.
3. Löschen Sie `~/Library/Application Support/Stepwave` und `~/Library/Logs/Stepwave.log`.

## Über Stepwave

Stepwave kann kostenlos verwendet werden. Die App enthält ihre Lizenz und die Lizenzen der Software, die in ihr steckt: Klicken
Sie mit der rechten Maustaste auf Stepwave in „Programme“, wählen Sie **Paketinhalt zeigen** und sehen Sie in `Contents/Resources`
nach.

Das Logo ist mit [Anybody](https://github.com/Etcetera-Type-Co/Anybody) gezeichnet, einer Schrift, die von schmal und fett bis
breit und leicht reicht. So wird aus einem Schritt eine Welle. Die Seite und die Website sind in der Atkinson Hyperlegible Next
gesetzt.
