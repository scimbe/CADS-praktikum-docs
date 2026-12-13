# 08 · NAT, DHCP und DNS als Experimente
[:material-file-pdf-box: Als PDF herunterladen](../../pdf/08-nat-dhcp-dns.pdf){ .md-button }

!!! info "Ihr schreibt hier keinen Code"
    Ihr bekommt einen fertigen Heimrouter (`gw`) in einer Mininet-Topologie
    (`topoP05`) und verändert ausschließlich **Parameter**. Jede Änderung wird
    vorher vorhergesagt und danach gemessen. Alles läuft im eigenen Desktop;
    das Experiment braucht kein Internet und funktioniert an jedem Standort
    gleich.

## Lernziele

- Ein Netzexperiment mit Hypothese, unabhängiger Variable (Parameter),
  abhängiger Variable (Messwert) und Kontrollvariablen durchführen.
- Den DHCP-Ablauf (DISCOVER, OFFER, REQUEST, ACK) im Mitschnitt erkennen und
  die Wirkung von **Poolgröße** und **Leasezeit** quantitativ belegen.
- Erklären, warum private Adressen ohne **NAT** keine Antwort aus dem
  „Internet“ bekommen, und die Adress- und Portumschreibung im Mitschnitt
  zeigen.
- Den **Quellport-Bereich** des NAT als begrenzte Ressource messen.
- Die Wirkung eines **DNS-Caches**, der **TTL** und des **negativen Cachings**
  (RFC 2308) an der Zahl der Anfragen beim zuständigen Nameserver belegen.

--8<-- "issue-feedback.md"

## Die Topologie `topoP05`

```text
  c1   c2   c3   c4        Clients ohne Adresse (holen sie per DHCP)
    \   |   |   /
         s1                LAN 192.168.50.0/24
         |
   gw-eth0 192.168.50.1    gw = Heimrouter: DHCP-Server, DNS-Cache, NAT
   gw-eth1 203.0.113.1
         |
         s2                "Internet" 203.0.113.0/24 (Dokumentationsnetz, RFC 5737)
        /  \
  web .80   ns .53         Webserver; zuständiger Nameserver für example.test
```

`web` und `ns` kennen **keine Route** zurück ins private Netz 192.168.50.0/24 –
genau wie ein Server im echten Internet.

Starten:

```bash
cd ~/rn-practice/topoP05
./start-topoP05.sh
```

Das Terminal, in dem ihr das Skript gestartet habt, bleibt mit der `mininet>`-Eingabe belegt. DHCP, DNS-Cache und NAT auf `gw` sind nach dem Start **aus**; ihr schaltet sie in Experiment 1 mit dem Auslieferungszustand ein. Es öffnen sich Terminals für `gw`, `c1` und `c2`. Für weitere Knoten:
`mininet> xterm c3 c4 web ns`. Die Werkzeuge liegen im Verzeichnis der
Topologie, in den Knoten-Terminals also unter `~/rn-practice/topoP05/`. Ihr
ruft sie nur mit anderen Parametern auf:

| Skript (Knoten) | Parameter | Zweck |
|---|---|---|
| `gw-dienste.sh` (gw) | `<letzte Pool-Adresse> <Leasezeit> <Cache-Größe> <negative TTL>` | DHCP-Server und DNS-Cache neu starten |
| `nat.sh` (gw) | `aus` · `masq` · `ports <von> <bis>` · `zeige` | NAT ein/aus, Portbereich, Zähler |
| `ns-start.sh` (ns) | `<TTL in s>` | Nameserver für `example.test` neu starten |
| `dhcp.sh` (c1–c4) | `start` · `stop` · `zeige` | Adresse holen, freigeben, Lease anzeigen |

Protokolle: `gw` schreibt nach `/tmp/topoP05/gw.log`, `ns` nach
`/tmp/topoP05/ns.log` (jede Anfrage eine Zeile `query[A] …`).

!!! tip "Messprotokoll"
    Legt für jedes Experiment eine Tabelle an: Parameter · Vorhersage ·
    gemessener Wert · Erklärung. Wiederholt jede Messung mindestens dreimal.
    Ein Experiment gilt erst als erledigt, wenn ihr eine Abweichung von der
    Vorhersage erklären könnt.

## Experiment 1 – DHCP: Poolgröße und Leasezeit

**Auslieferungszustand** (auf `gw`):

```bash
~/rn-practice/topoP05/gw-dienste.sh 192.168.50.20 12h 150 0
```

**1a – Der Ablauf.** Startet auf `gw` einen Mitschnitt und holt auf `c1` eine
Adresse:

```bash
# gw
tcpdump -n -i gw-eth0 -v port 67 or port 68
# c1
~/rn-practice/topoP05/dhcp.sh start
~/rn-practice/topoP05/dhcp.sh zeige
```

- Ordnet die vier Pakete DISCOVER, OFFER, REQUEST, ACK zu. Welche gehen an
  die Broadcast-Adresse, und warum muss das so sein?
- Welche Optionen liefert der Server mit (Router, DNS-Server, Leasezeit)? Wo
  seht ihr sie in `dhcp.sh zeige` wieder?
- Was steht in `/tmp/topoP05/gw.leases`? (Erste Spalte: Ablaufzeitpunkt als Unix-Zeit, `date -d @<zahl>`.)

**1b – Poolgröße (unabhängige Variable: letzte Pool-Adresse).**
Vorhersage zuerst: Wie viele der vier Clients bekommen eine Adresse, wenn der
Pool bei `192.168.50.10` beginnt und bei `192.168.50.12` endet?

```bash
# auf c1..c4 vorher jeweils: ~/rn-practice/topoP05/dhcp.sh stop
# gw
~/rn-practice/topoP05/gw-dienste.sh 192.168.50.12 12h 150 0
# danach nacheinander auf c1, c2, c3, c4
~/rn-practice/topoP05/dhcp.sh start
```

- Was meldet der vierte Client (`leasefail`), und was steht dazu in `gw.log`?
- Was passiert, wenn ihr auf `c1` `dhcp.sh stop` ausführt und auf `c4`
  erneut `dhcp.sh start`? Erklärt das Ergebnis mit dem Wort „Lease“.

**1c – Leasezeit (unabhängige Variable: Leasezeit; abhängig: DHCP-Pakete
pro Minute).** Setzt den Pool wieder auf `.20` und messt mit `12h` und mit
`2m`:

```bash
# gw
~/rn-practice/topoP05/gw-dienste.sh 192.168.50.20 2m 150 0
# c1: stop, dann start; danach 3 Minuten warten
# gw
grep 'DHCPREQUEST(gw-eth0)' /tmp/topoP05/gw.log | tail -6   # nur die letzten Zeilen zählen
```

- Nach wie vielen Sekunden erneuert der Client? Lest es an den Zeitstempeln
  der `DHCPREQUEST`-Zeilen in `gw.log` und an `ereignis=renew` in
  `dhcp.sh zeige` ab. Welcher Anteil der Leasezeit ist das (T1, RFC 2131)?
- Rechnet hoch: DHCP-Pakete pro Stunde und Client bei `2m` gegenüber `12h`.
  Welchen Vorteil erkauft man sich mit der kurzen Leasezeit?

## Experiment 2 – NAT: ohne, mit, und mit knappen Ports

Holt auf `c1` eine Adresse (Pool `.20`, Leasezeit `12h`).

**2a – Ohne NAT.** Vorhersage: Kommt eine HTTP-Antwort von `web` zurück?

```bash
# gw
~/rn-practice/topoP05/nat.sh aus
# web
tcpdump -n -i web-eth0 tcp port 80
# c1
curl -m 4 http://203.0.113.80/
```

- Kommt die Anfrage bei `web` an? Mit welcher Absenderadresse?
- Warum kommt trotzdem keine Antwort zurück? (Tipp: `ip route` auf `web`.)

**2b – Mit NAT.**

```bash
# gw
~/rn-practice/topoP05/nat.sh masq
# c1
curl -m 4 http://203.0.113.80/
# gw
~/rn-practice/topoP05/nat.sh zeige
```

- Welche Absenderadresse und welchen Quellport sieht `web` jetzt? Vergleicht
  mit Adresse und Quellport, die `c1` benutzt (Mitschnitt zusätzlich auf `gw-eth0`).
  Wird der Port hier überhaupt umgeschrieben? (Vergleicht später mit 2c.)
- Die Zähler in `nat.sh zeige` steigen nur um das **erste** Paket jeder
  neuen Verbindung (wiederholte SYNs einer nicht zustande gekommenen zählen mit). Warum genügt es, nur dieses eine Paket durch die NAT-Regel zu
  schicken?

**2c – Knappe Ports (unabhängige Variable: Größe des Portbereichs).**
Vorhersage: Wie viele gleichzeitige TCP-Verbindungen von `c1` zu `web` sind
möglich, wenn das NAT nur zwei Quellports hat?

```bash
# gw
~/rn-practice/topoP05/nat.sh ports 40000 40001
# c1: drei Verbindungen offen halten (jede im Hintergrund)
nc 203.0.113.80 80 &
nc 203.0.113.80 80 &
nc 203.0.113.80 80 &
# web
ss -tn state established '( sport = :80 )'
```

- Wie viele Verbindungen sind auf `web` etabliert, mit welchen Quellports?
- Was passiert mit der dritten? Prüft es im Mitschnitt auf `gw-eth0` und
  `gw-eth1`.
- Ein Heimrouter hat rund 64 000 Ports pro öffentlicher Adresse. Schätzt ab,
  wie viele Haushalte sich bei Carrier-Grade-NAT eine Adresse teilen können,
  wenn jeder Haushalt im Mittel 300 gleichzeitige Verbindungen hat.

Beendet die `nc`-Prozesse mit `kill %1 %2 %3` und setzt `nat.sh masq` zurück.

## Experiment 3 – DNS: Cache, TTL und negatives Caching

Abhängige Variable in allen Teilen ist die **Zahl der Anfragen, die beim
zuständigen Nameserver `ns` ankommen**:

```bash
# ns (Zählung vorher und nachher)
grep -c 'query\[A\]' /tmp/topoP05/ns.log
```

Die Clients fragen den Cache auf `gw` (`dig @192.168.50.1 <name>`).

**3a – Cache an und aus (unabhängige Variable: Cache-Größe 150 und 0).**
Vorhersage: Wie viele Anfragen kommen bei `ns` an, wenn `c1` denselben Namen
zweimal hintereinander auflöst?

```bash
# gw
~/rn-practice/topoP05/gw-dienste.sh 192.168.50.20 12h 150 0
# c1
dig @192.168.50.1 shop.example.test
dig @192.168.50.1 shop.example.test
```

Wiederholt mit Cache-Größe `0`. Vergleicht außerdem das `aa`-Flag (authoritative answer) beider
Antworten. (Die `Query time` hilft hier nicht: das Labornetz hat keine Verzögerung.)

**3b – TTL (unabhängige Variable: TTL auf `ns`).**

```bash
# ns
~/rn-practice/topoP05/ns-start.sh 5
# c1: dreimal im Abstand von 3 Sekunden
dig +noall +answer @192.168.50.1 web.example.test
```

- Wie verändert sich die TTL in der Antwort von Abfrage zu Abfrage?
- Wann kommt die nächste Anfrage bei `ns` an? Setzt danach die TTL wieder auf
  `300` (`ns-start.sh 300`).
- Wenn der Betreiber von `web.example.test` die Adresse ändert: Wie lange
  sehen Clients hinter `gw` höchstens die alte Adresse, bei TTL 5 und bei
  TTL 300? Was kostet die kleine TTL?

**3c – Negatives Caching (unabhängige Variable: negative TTL).**
Eine App fragt regelmäßig nach einem Namen, den es nicht gibt:

```bash
# c1: dreimal
dig @192.168.50.1 telemetrie.example.test
# ns
grep -c 'query\[A\] telemetrie' /tmp/topoP05/ns.log
```

Messt mit negativer TTL `0` und mit `60`
(`gw-dienste.sh 192.168.50.20 12h 150 60`).

- Welcher Status steht in jeder Antwort?
- Wie viele Anfragen erreichen `ns` jeweils? Erklärt den Unterschied mit
  RFC 2308. Hinweis: `ns` liefert hier kein SOA mit, die negative TTL legt
  der Cache auf `gw` selbst fest (vierter Parameter von `gw-dienste.sh`).
- Welche Nebenwirkung hat eine große negative TTL, wenn der Name kurz darauf
  angelegt wird?

## Abgabe

Euer Messprotokoll mit den drei Tabellen (DHCP, NAT, DNS), je Experiment ein
Satz Fazit: *Was bringt der Parameter, und was kostet er?*

Beenden: `mininet> quit`.
