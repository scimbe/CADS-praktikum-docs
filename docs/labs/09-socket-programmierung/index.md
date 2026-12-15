# 09 · Socket-Programmierung TCP/UDP: messen und optimieren
[:material-file-pdf-box: Als PDF herunterladen](../../pdf/09-socket-programmierung.pdf){ .md-button }

!!! info "Ihr bekommt lauffähigen Code"
    Zu jedem Experiment gehört ein kleines Python-Programm (Client und Server),
    das **bewusst naiv** geschrieben ist: Es funktioniert, aber es ist langsam
    oder falsch, sobald das Netz nicht mehr ideal ist. Ihr messt zuerst, sagt
    dann die Wirkung einer Änderung voraus, ändert den Code und messt erneut.
    Jedes Programm gibt seinen Messwert selbst aus (Zeit, Durchsatz, Zahl der
    Verluste). Alles läuft im eigenen Desktop und braucht kein Internet.

## Lernziele

- Erklären, warum ein TCP-Strom **keine Nachrichtengrenzen** kennt, und
  Nachrichten mit einem Längenpräfix wieder herstellen.
- Das Zusammenspiel von **Nagle-Algorithmus** und **verzögerter Bestätigung**
  (Delayed ACK) als Wartezeit je Anfrage messen und vermeiden.
- Die Kosten von **Verbindungsaufbau**, **persistenter Verbindung** und
  **Pipelining** in Round-Trip-Zeiten ausdrücken.
- Zeigen, dass ein zu klein gesetzter **Socket-Puffer** den Durchsatz auf
  rund *Puffer ÷ RTT* begrenzt, und einen sinnvollen Wert aus dem
  Bandbreite-Verzögerung-Produkt ableiten.
- Erklären, warum `sendto()` bei UDP „Erfolg“ meldet, obwohl Datagramme
  verloren gehen, Verluste über **Sequenznummern** zählen und mit **Pacing**
  vermeiden.

--8<-- "issue-feedback.md"

Dieses Blatt ergänzt [Blatt 04](../04-tcp-udp-congestion/index.md): Dort messt
ihr Durchsatz und Staukontrolle mit fertigen Werkzeugen (`iperf`). Hier
schreibt und verbessert ihr selbst das Programm, das den Socket benutzt.

## Die Topologie `topoP06`

```text
  h1 ------ s1 ------ h2
  10.0.0.1          10.0.0.2
           Engpass-Link (netz.sh): Verzögerung, Rate, Verlust
```

Der Link zwischen `s1` und `h2` ist der Engpass. Beim Start gilt
**RTT 50 ms, 10 Mbit/s, kein Verlust**. Ihr könnt die Werte beim Start
angeben oder jederzeit im laufenden Betrieb ändern.

!!! info "Wo arbeitet ihr? (Windows, macOS, Linux)"
    Alles läuft im **Desktop im Browser** (Firefox, Chrome oder Safari), auf
    jedem Betriebssystem gleich; auf eurem Rechner wird nichts installiert.
    Die Befehle gebt ihr in die Terminals **im Desktop** ein: das
    Startterminal (danach `mininet>`) und die Fenster `h1` und `h2`.

    - **Wo welcher Befehl hingehört**, steht davor: `h1$` = Fenster von
      `h1`, `h2$` = Fenster von `h2`, `mininet>` = Startterminal.
      `./netz.sh` geht in jedem dieser Terminals.
    - **macOS:** Im Desktop gilt die Taste ++ctrl++ (control), nicht
      ++cmd++: Abbrechen mit control+C, Kopieren und Einfügen im Terminal mit
      control+Umschalt+C bzw. control+Umschalt+V.
    - **Windows und Linux:** ++ctrl+c++ bricht ab; Kopieren und Einfügen im
      Terminal mit ++ctrl+shift+c++ bzw. ++ctrl+shift+v++.
    - Fängt der Browser eine Tastenkombination ab (z. B. ++ctrl+w++ schließt
      den Tab), nutzt das Menü des Terminals (*Bearbeiten*).

Starten:

```bash
cd ~/rn-practice/topoP06
./start-topoP06.sh              # RTT 50 ms, 10 Mbit/s, 0 % Verlust
./start-topoP06.sh 20 10 0      # oder: RTT in ms, Rate in Mbit/s, Verlust in %
```

Das Terminal, in dem ihr das Skript gestartet habt, bleibt mit der
`mininet>`-Eingabe belegt. Es öffnen sich Terminals für `h1` und `h2`; sie
liegen anfangs **genau übereinander** (und unter dem Startterminal). Schiebt
sie gleich nebeneinander, sonst seht ihr nur eines. Ist die Schrift zu klein:
Menü *Ansicht → Vergrößern* im Terminal. Alle
Werkzeuge liegen im Verzeichnis der Topologie, in den Knoten-Terminals also
unter `~/rn-practice/topoP06/`. Welches Fenster zu welchem Knoten gehört, zeigt
nur der Fenstertitel (*Node: h1*), die Eingabezeile lautet in beiden
`root@…:~/rn-practice/topoP06#`: Ihr arbeitet dort als `root`, auch eure
Kopien gehören `root`.

| Datei | Aufruf | Zweck |
|---|---|---|
| `netz.sh` | `./netz.sh <RTT ms> <Mbit/s> [Verlust %] [Warteschlange]` · `./netz.sh zeige` | Engpass ändern bzw. anzeigen (in jedem Terminal) |
| `nagle.py` | `server` · `client 10.0.0.2 [Anzahl]` | Experiment 1 |
| `verbindungen.py` | `server` · `client 10.0.0.2 [Anzahl]` | Experiment 2 |
| `nachrichten.py` | `server [rahmen]` · `client 10.0.0.2` | Experiment 3 |
| `puffer.py` | `server [Puffer]` · `client 10.0.0.2 [MByte] [Puffer]` | Experiment 4 |
| `udp.py` | `empfaenger` · `sender 10.0.0.2 [Anzahl]` | Experiment 5 |

Der Server läuft immer in `h2`, der Client in `h1`. Ein Server belegt sein
Terminal, bis ihr ++ctrl+c++ drückt.

!!! warning "Prozesse nie mit `pkill` oder `killall` beenden"
    Die Mininet-Knoten teilen sich die Prozessliste mit eurem Desktop; ein
    `pkill python3` beendet auch Desktop-Dienste. Beendet Programme mit
    ++ctrl+c++ oder `kill <PID>`.

!!! tip "Eigene Kopie bearbeiten"
    Ändert nicht die Originale, sondern eine Kopie, zum Beispiel
    `cp nagle.py nagle2.py` und dann `nano nagle2.py`. So könnt ihr jederzeit
    vorher und nachher vergleichen. Beide Seiten (Client in `h1`, Server in
    `h2`) lesen dieselben Dateien.

!!! tip "Messprotokoll"
    Legt für jedes Experiment eine Tabelle an: Änderung · Vorhersage ·
    gemessener Wert · Erklärung. Wiederholt jede Messung mindestens dreimal und
    notiert die Spannweite. Ein Experiment gilt erst als erledigt, wenn ihr
    eine Abweichung von der Vorhersage erklären könnt.

## Experiment 1 – Anfrage und Antwort: Nagle und verzögerte Bestätigung

`nagle.py` ist ein Dienst, der Anfragen mit einer Antwort quittiert. Der
Client schickt jede Anfrage in **zwei** `send()`-Aufrufen: erst einen
8-Byte-Kopf mit der Länge, dann 100 Byte Inhalt.

```bash
h2$ python3 nagle.py server
h1$ python3 nagle.py client 10.0.0.2 100
```

**1a – Messen.** Stellt zuerst ein Netz mit kleiner Verzögerung ein
(`./netz.sh 2 10 0`).

- Wie lange dauert eine Anfrage, wenn die RTT 2 ms beträgt? Welche Zeit
  erwartet ihr (Vorhersage), wenn nur Hin- und Rückweg zählen?
- Wiederholt bei RTT 50 ms (`./netz.sh 50 10 0`). Wie weit liegt der
  Messwert über *einer* RTT? Hängt die Differenz von der RTT ab?
- Mitschnitt auf `h2`: Das `h2`-Terminal ist mit dem Server belegt. Startet
  den Server dafür im Hintergrund und den Mitschnitt davor:
  `python3 nagle.py server &`, dann `tcpdump -q -n -i h2-eth0 tcp port 9101`,
  im `h1`-Terminal `python3 nagle.py client 10.0.0.2 10`. Danach
  ++ctrl+c++ für `tcpdump` und `kill %1` für den Server (nicht `pkill`).
  Wann geht das Paket mit den 100 Byte Inhalt ab, und worauf wartet der
  Client? Wann bestätigt der Server das erste Paket?
  Achtung beim Ablesen: Pakete, die `h2` **sendet**, zeigt `tcpdump` auf
  `h2-eth0` erst nach der Verzögerung des Engpasses an (eine halbe RTT, bei
  RTT 50 ms also 25 ms später). Zieht diesen Versatz von der Bestätigungszeit
  ab. Zieht das Terminal breit, damit die Zeilen nicht umbrechen.

**1b – Ursache.** Der Nagle-Algorithmus hält kleine Segmente zurück, solange
noch unbestätigte Daten unterwegs sind. Der Empfänger bestätigt wiederum nicht
sofort, sondern wartet auf Daten zum Mitschicken (verzögerte Bestätigung).
Beschreibt, wie beide zusammen die Wartezeit erzeugen, und gebt die
Größenordnung der Wartezeit in Millisekunden an.

**1c – Optimieren (zwei Wege).** Ändert in einer Kopie den Client:

1. Kopf und Inhalt in **einem** Aufruf senden.
2. Alternativ den Nagle-Algorithmus für den Socket abschalten
   (Socket-Option `TCP_NODELAY` auf Ebene `IPPROTO_TCP`).

Messt beide Varianten bei RTT 2 ms und bei RTT 50 ms.

| Variante | RTT 2 ms: ms je Anfrage | RTT 50 ms: ms je Anfrage |
|---|---|---|
| naiv (zwei `send()`) | | |
| ein `sendall()` | | |
| `TCP_NODELAY` | | |

- Warum ist der erste Weg trotzdem der bessere? (Hinweis: Die Zeiten sind
  gleich; zählt die Segmente je Anfrage im Mitschnitt. Server im Hintergrund wie
  in 1a, dann im `h2`-Terminal
  `tcpdump -l -q -n -i h2-eth0 src 10.0.0.1 and port 9101` und je Variante
  den Client mit 10 Anfragen starten.)

## Experiment 2 – Verbindungen: neu, persistent, Pipelining

`verbindungen.py` ist ein Abfragedienst: eine Zeile Anfrage, eine Zeile
Antwort. Der Client ist so geschrieben, dass er **für jede Anfrage eine neue
Verbindung** öffnet. Der Server kann mehrere Anfragen je Verbindung
beantworten, auch wenn sie gebündelt eintreffen.

```bash
h2$ python3 verbindungen.py server
h1$ python3 verbindungen.py client 10.0.0.2 20
```

Stellt RTT 50 ms ein (`./netz.sh 50 10 0`).

**2a – Vorhersage.** Wie viele RTT kostet eine Anfrage mit Verbindungsaufbau
(Handshake, Anfrage, Antwort)? Welche Gesamtzeit erwartet ihr für 20 Anfragen?
Messt sie und rechnet die Zeit je Anfrage in RTT um.

**2b – Persistente Verbindung.** Öffnet die Verbindung **einmal** vor der
Schleife (aber nach `t0`, der Verbindungsaufbau zählt mit) und schließt sie
danach. Vorhersage: wie viele RTT je Anfrage jetzt?
Messen.

**2c – Pipelining.** Schickt alle 20 Anfragen **zuerst** (ein einziger
`sendall()` mit allen Zeilen) und lest danach alle 20 Antworten. Vorhersage der
Gesamtzeit in RTT, dann messen. Liegt die Messung deutlich über der Vorhersage,
seht euch an, wie der Server seine 20 Antworten abschickt, und denkt an
Experiment 1.

| Variante | Gesamtzeit (s) | Zeit je Anfrage (ms) | in RTT je Anfrage |
|---|---|---|---|
| neue Verbindung je Anfrage | | | |
| persistente Verbindung | | | |
| Pipelining | | | |

- Wiederholt alle drei Varianten bei RTT 20 ms. Welche Größe der
  Gesamtzeit verändert sich proportional zur RTT, welche nicht?
- Welche Voraussetzung muss der Server für Pipelining erfüllen, und was
  passiert mit der Reihenfolge der Antworten?
- Warum benutzen Browser trotz der Zeitersparnis nicht beliebig viele
  gleichzeitige Anfragen je Verbindung ohne Weiteres? Nennt ein Risiko.

## Experiment 3 – Nachrichten über einen Bytestrom

`nachrichten.py` schickt 30 Nachrichten der Längen 20, 900 und 3000 Byte
(reihum). Jede Nachricht hat die Form `[Nummer|Länge|…]` und lässt sich daher
selbst prüfen. Der Client geht davon aus, dass **ein `recv()` genau eine
Nachricht** liefert, und zählt, wie viele gültig sind. Er prüft **je
`recv()`-Aufruf**: Die Summe aus „gültig“ und „kaputt“ ist die Zahl der
Aufrufe, nicht die 30 gesendeten Nachrichten.

```bash
h2$ python3 nachrichten.py server
h1$ python3 nachrichten.py client 10.0.0.2
```

**3a – Messen.** Stellt zuerst `./netz.sh 50 10 0` ein. Wie viele der 30
Nachrichten erkennt der Client als gültig? Wiederholt die Messung dreimal und
bei schnellem Netz (`./netz.sh 2 100 0`). Schwankt das Ergebnis, und warum
(nicht)?

**3b – Ursache.** Erklärt mit den Begriffen *Segment*, *MSS* und
*Bytestrom*, warum ein `recv()` weniger oder mehr als eine Nachricht liefern
kann. Der Client liest mit `s.recv(2048)`, also höchstens 2048 Byte je
Aufruf. Welche der drei Nachrichtengrößen wird sicher zerteilt, welche
zusammengefasst? Was geschieht mit allen Nachrichten **nach** der ersten
zerteilten?

**3c – Framing.** Der Server kennt eine zweite Betriebsart,
`python3 nachrichten.py server rahmen`: Vor jeder Nachricht steht ihre Länge
als 4-Byte-Zahl (Netzwerk-Bytefolge, `struct.pack("!I", …)`). Ändert eine Kopie
des Clients so, dass er

1. genau 4 Byte liest (Achtung: auch dafür genügt ein einzelnes `recv(4)` nicht
   garantiert, schreibt eine Hilfsfunktion, die erst zurückkehrt, wenn die
   verlangte Zahl Bytes da ist),
2. daraus die Länge bestimmt und
3. genau so viele Bytes für die Nachricht liest.

Zu ersetzen ist im Client die Zeile `daten = s.recv(2048)`. Eine fertige
Hilfsfunktion zum Vorbild steht in `nagle.py`: `lies(sock, n)`. Bearbeitet die
Kopie mit `nano`; mehrzeilige Änderungen mit `sed` gehen leicht schief.

Messt erneut: Gültige Nachrichten vorher und nachher? Die Hilfsfunktion
aus Schritt 1 ist die wichtigste Änderung des ganzen Blatts, ihr braucht sie in
fast jedem Socket-Programm.

- Welche andere Möglichkeit außer dem Längenpräfix gibt es, Nachrichten
  abzugrenzen (denkt an `verbindungen.py`)? Wann ist sie ungeeignet?
- Wie verhält sich UDP an dieser Stelle? (Experiment 5 zeigt es.)

## Experiment 4 – Socket-Puffer: „Tuning“, das bremst

`puffer.py` überträgt Daten, bis der Empfänger sie quittiert hat, und gibt den
Durchsatz aus. Im Quelltext steht oben ein „Tipp aus einem Forum“: Die Puffer
selbst setzen (`SO_SNDBUF`, `SO_RCVBUF`). Der Wert `PUFFER` gilt, wenn ihr beim
Start keinen angebt; ihr könnt ihn auf der Kommandozeile überschreiben.

```bash
h2$ python3 puffer.py server            # Puffer aus der Datei
h1$ python3 puffer.py client 10.0.0.2 2 # 2 MByte
```

Stellt RTT 50 ms und 10 Mbit/s ein (`./netz.sh 50 10 0`). Beide Seiten müssen
denselben Puffer benutzen: Start `server <Puffer>` und `client 10.0.0.2 2
<Puffer>`, für den Kernel-Wert ausdrücklich `auto`:

```bash
h2$ python3 puffer.py server auto
h1$ python3 puffer.py client 10.0.0.2 2 auto
```

Für jeden neuen Pufferwert beendet ihr den Server mit ++ctrl+c++ und startet
ihn neu; wartet danach eine Sekunde, bevor ihr den Client startet (sonst
„Connection refused“).

**4a – Vorhersage.** Der Sender kann höchstens einen Puffer voll Daten
unbestätigt unterwegs haben und dann auf die Bestätigung warten. Welcher
Durchsatz ergibt sich daraus für 8192 Byte bei 50 ms RTT
(Durchsatz ≈ Puffer ÷ RTT)? Berechnet auch den Wert für 16384 Byte. Messt
anschließend den Standardwert aus der Datei.

**4b – Messreihe.** Messt für folgende Puffer und tragt die Werte ein.
`auto` lässt den Kernel wählen, der den Puffer dann selbst anpasst.

| Puffer | Vorhersage (Mbit/s) | gemessen (Mbit/s) |
|---|---|---|
| 8192 | | |
| 16384 | | |
| 65536 | | |
| 131072 | | |
| auto | | |

**4c – Der richtige Wert.** Berechnet das **Bandbreite-Verzögerung-Produkt**
(Rate × RTT, in Byte) dieser Strecke. Warum erreicht ein deutlich größerer
Puffer nicht mehr als das Produkt? Ändert die Strecke auf 20 Mbit/s und
100 ms RTT (`./netz.sh 100 20 0`) und messt 65536, 131072, 262144, 1000000 und
`auto`, jetzt mit **10 MByte** (`client 10.0.0.2 10 <Puffer>`; mit 2 MByte
ist die Übertragung vorbei, bevor TCP die volle Rate erreicht): Welcher Puffer ist jetzt nötig, und reicht der Wert von vorher? Warum
bringt 1000000 nicht mehr als 262144? (Der Kernel begrenzt explizit gesetzte
Puffer nach oben und verdoppelt den angegebenen Wert intern, um
Verwaltungsdaten unterzubringen.)

- Warum ist „nichts setzen“ meistens die beste Wahl? Wann wäre ein expliziter
  Wert dennoch sinnvoll?

## Experiment 5 – UDP: `sendto()` meldet Erfolg, Daten gehen trotzdem verloren

`udp.py` schickt Datagramme zu 1000 Byte Nutzlast mit Sequenznummern. Der
Empfänger zählt, was ankommt, und meldet 2 s nach dem letzten Datagramm die
Zahl der Verluste. Der Sender schickt **so schnell er kann**.

```bash
h2$ python3 udp.py empfaenger
h1$ python3 udp.py sender 10.0.0.2 3000
```

Stellt RTT 50 ms und 10 Mbit/s ein (`./netz.sh 50 10 0`).

**5a – Messen.** Wie viele Datagramme meldet `sendto()` als gesendet, wie viele
kommen an? Welche Senderate gibt der Sender an, und welche Rate kann der Link
höchstens tragen? Wo gehen die Datagramme verloren (Tipp:
`./netz.sh zeige`, Zeile `dropped` unter `s1-eth2`; in den Knoten-Terminals
gibt es `s1-eth2` nicht, `netz.sh` findet das Gerät selbst)?

**5b – Pacing.** Der Sender soll höchstens so schnell senden, wie der Link
trägt. Rechnet aus, wie viel Zeit zwischen zwei Datagrammen vergehen muss
(1000 Byte Nutzlast plus rund 42 Byte Köpfe, 10 Mbit/s), und tragt den Wert
in `PAUSE` ein (Sekunden, `time.sleep`). Messt für mindestens drei Werte
unterhalb und oberhalb des berechneten:

| PAUSE (s) | Senderate (Mbit/s) | verloren |
|---|---|---|
| 0 | | |
| | | |
| | | |
| | | |

- Warum sind die gemessenen Senderaten niedriger als der Kehrwert von `PAUSE`
  erwarten lässt? (Hinweis: Genauigkeit von `time.sleep`.)
- Pacing mit fester Pause kennt den Link nicht. Was passiert, wenn ihr danach
  die Rate auf 5 Mbit/s senkt (`./netz.sh 50 5 0`)? Wie würde ein Sender die
  richtige Rate selbst finden (denkt an das, was TCP tut)?

**5c – Zufälliger Verlust.** Setzt einen Verlust von 1 % und lasst den Sender
mit dem Pacing aus 5b laufen (`./netz.sh 50 10 1`).

- Wie viele Datagramme gehen jetzt verloren, und hilft Pacing dagegen?
- Wie unterscheiden sich Verlust durch Überlast und zufälliger Verlust im
  Messwert, und wie reagiert TCP in beiden Fällen (vergleicht mit
  [Blatt 04](../04-tcp-udp-congestion/index.md))?
- Was müsste eine Anwendung über UDP selbst tun, damit nichts verloren geht?
  Welche Bausteine aus diesem Blatt braucht sie dafür (Sequenznummer, Framing, Zeitüberschreitung)?

## Abgabe

Euer Messprotokoll mit den fünf Tabellen, je Experiment ein Satz Fazit:
*Welche Änderung bringt wie viel, und was kostet sie?* Hängt den geänderten
Quelltext der Kopien an (nur die geänderten Zeilen kennzeichnen).

Beenden: `mininet> quit`.
