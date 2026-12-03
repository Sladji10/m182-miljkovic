# M182 – Auftrag Honeypots mit Cowrie

**Modul:** M182  
**Auftrag:** Honeypots  
**Datum:** 03.12.2026  

---

## Inhaltsverzeichnis

- [1. Ausgangslage und Ziel](#1-ausgangslage-und-ziel)
- [2. Testumgebung](#2-testumgebung)
- [3. Installation](#3-installation)
- [4. SSH-Tests und Logauswertung](#4-ssh-tests-und-logauswertung)
- [5. Erkenntnisse und Fazit](#5-erkenntnisse-und-fazit)

---

## 1. Ausgangslage und Ziel

Im Rahmen des Moduls M182 habe ich Cowrie als SSH-Honeypot eingerichtet. Cowrie stellt einen SSH-Dienst mit simulierter Shell bereit und protokolliert die Interaktionen. Ich wollte herausfinden, welche Informationen bei einem abgelehnten Login, einer erfolgreichen Anmeldung und den anschliessenden Shell-Eingaben aufgezeichnet werden.

## 2. Testumgebung

| Eigenschaft | Wert |
|---|---|
| Hostsystem | Windows (amd64) |
| Terminal | Windows PowerShell |
| Docker Desktop | 4.101.0 |
| Docker Engine | 29.10.1 |
| Docker-Kontext | `desktop-linux` |
| Image | `cowrie/cowrie:latest` |
| Containername | `m182-cowrie` |
| Container-ID (gekürzt) | `590ba4061940` |
| Lokaler SSH-Zugang | `127.0.0.1:2222` |

## 3. Installation

Zuerst habe ich mit `docker version` geprüft, ob Docker Desktop läuft. Anschliessend habe ich das Cowrie-Image heruntergeladen, den Container gestartet und seinen Status kontrolliert.

~~~powershell
docker version
docker pull cowrie/cowrie:latest
docker run -d --name m182-cowrie -p 127.0.0.1:2222:2222 cowrie/cowrie:latest
docker ps --filter name=m182-cowrie
~~~

Mit `-d` startet der Container im Hintergrund. Die Portzuordnung leitet Verbindungen von `127.0.0.1:2222` auf den SSH-Port `2222` im Container weiter. Dadurch konnte ich den Honeypot lokal vom Windows-Rechner aus testen. `docker ps` zeigte den Status `Up` und die Zuordnung `127.0.0.1:2222->2222/tcp`.

**Image-Digest:** `sha256:bb427704a27b1c18f5988292db9473944aa5d4055b749125702d569f352ea299`

![Laufender Cowrie-Container und Portzuordnung](../Screenshots/24.png)

## 4. SSH-Tests und Logauswertung

### 4.1 Abgelehnter Login

Ich habe mich per SSH als `root` mit dem lokalen Honeypot verbunden. Bei beiden Tests habe ich die Anmeldung per SSH-Schlüssel deaktiviert, um gezielt die Passwortanmeldung zu prüfen.

~~~powershell
ssh -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 -p 2222 root@127.0.0.1
~~~

Beim ersten Verbindungsaufbau habe ich den ED25519-Hostschlüssel des lokalen Honeypots bestätigt. Beim ersten Test habe ich `root` als Testpasswort eingegeben. Cowrie lehnte die Anmeldung ab. Der SSH-Client zeigte `Permission denied`.

![Abgelehnter SSH-Anmeldeversuch](../Screenshots/25.png)

### 4.2 Erfolgreicher Login und Shell-Befehle

Für den zweiten Test habe ich denselben SSH-Befehl mit dem Laborpasswort `Labor123` verwendet. Nach der Anmeldung habe ich in der simulierten Shell geprüft, welchen Benutzer, welches Arbeitsverzeichnis und welche Verzeichnisinhalte Cowrie anzeigt.

~~~sh
whoami
pwd
ls
exit
~~~

Die Shell zeigte den Hostnamen `svr04`. `whoami` gab `root` zurück, `pwd` zeigte `/root` und `ls` lieferte keine sichtbare Ausgabe. Anschliessend beendete ich die SSH-Sitzung mit `exit`.

![Befehle in der simulierten Cowrie-Shell](../Screenshots/26.png)

### 4.3 Protokolle und Fehlerbehebung

Beim Versuch, die JSON-Datei über `docker exec` und `sh -c` zu lesen, meldete Docker den folgenden Fehler:

~~~text
exec: "sh": executable file not found in $PATH
~~~

PowerShell hatte diese Meldung zunächst als JSON zu lesen versucht. Für die Auswertung habe ich deshalb die Container-Logs direkt mit `docker logs` abgerufen. Mit `Select-String` habe ich die relevanten Anmelde- und Befehlszeilen gefiltert.

~~~powershell
docker logs --tail 150 m182-cowrie 2>&1 | Select-String 'login attempt|CMD:'
~~~

| Uhrzeit (UTC) | Beobachtung | Sitzungs-ID |
|---|---|---|
| 11:58:56 | Anmeldung mit `root / root` abgelehnt (`failed`) | `e68734f39db1` |
| 12:00:16 | Anmeldung mit `root / Labor123` erfolgreich (`succeeded`) | `9515c5d153b0` |
| 12:00:23–12:01:11 | Eingaben `whoami`, `pwd`, `ls` und `exit` als `CMD:` erfasst | `9515c5d153b0` |

Cowrie führte bei beiden Tests `172.17.0.1` als Quell-IP im Log auf. Der SSH-Client hatte sich mit der lokalen Hostadresse `127.0.0.1` verbunden.

![Cowrie-Logs mit Anmeldeversuchen und Befehlen](../Screenshots/27.png)

## 5. Erkenntnisse und Fazit

Cowrie zeichnete sowohl abgelehnte als auch erfolgreiche SSH-Anmeldungen auf. Nach der erfolgreichen Anmeldung konnte ich in den Logs sehen, welche Befehle in der simulierten Shell eingegeben wurden. Die Sitzungs-ID `9515c5d153b0` verbindet die erfolgreiche Anmeldung mit den vier folgenden Eingaben. Das Log enthielt auch die eingegebenen Laborpasswörter im Klartext.

In einem überwachten Netzwerk kann ein SSH-Honeypot auf unerwartete Zugriffe aufmerksam machen. Die aufgezeichneten Eingaben können bei der Untersuchung helfen, indem sie zeigen, welche Informationen jemand nach der Anmeldung gesucht hat.

## Quellen

- [M182 – Arbeitsauftrag Honeypots](https://gitlab.com/ch-tbz-it/Stud/m182/m182/-/blob/KES/auftraege/honeypots.md)
- [Cowrie – Docker-Installation](https://docs.cowrie.org/en/latest/docker/README.html)
- [Cowrie – Funktionsweise und Protokollierung](https://docs.cowrie.org/en/stable/README.html)
