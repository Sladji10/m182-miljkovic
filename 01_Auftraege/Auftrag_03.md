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
| Lokaler SSH-Zugang | `127.0.0.1:2222` |

## 3. Installation

Zuerst habe ich mit `docker version` geprüft, ob Docker Desktop läuft. Anschliessend habe ich das Cowrie-Image heruntergeladen, den Container gestartet und seinen Status kontrolliert.

~~~powershell
docker version
docker pull cowrie/cowrie:latest
docker run -d --name m182-cowrie -p 127.0.0.1:2222:2222 cowrie/cowrie:latest
docker ps --filter name=m182-cowrie
~~~

Mit `-d` startet der Container im Hintergrund. Die Portzuordnung leitet Verbindungen von `127.0.0.1:2222` auf den SSH-Port `2222` im Container weiter. Dadurch konnte ich den Honeypot lokal vom Windows-Rechner aus testen.

![Laufender Cowrie-Container und Portzuordnung](../Screenshots/01-docker-start.png)

## 4. SSH-Tests und Logauswertung

### 4.1 Abgelehnter Login

Ich habe mich per SSH als `root` mit dem lokalen Honeypot verbunden. Bei beiden Tests habe ich die Anmeldung per SSH-Schlüssel deaktiviert, um gezielt die Passwortanmeldung zu prüfen.

~~~powershell
ssh -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 -p 2222 root@127.0.0.1
~~~

Beim ersten Test habe ich `root` als Testpasswort eingegeben. Cowrie lehnte die Anmeldung ab. Der SSH-Client zeigte `Permission denied`.

![Abgelehnter SSH-Anmeldeversuch](../Screenshots/02-login-abgelehnt.png)

### 4.2 Erfolgreicher Login und Shell-Befehle

Für den zweiten Test habe ich denselben SSH-Befehl mit dem Laborpasswort `M182-Labor-2026` verwendet. Nach der Anmeldung habe ich in der simulierten Shell geprüft, welchen Benutzer, welches Arbeitsverzeichnis und welche Verzeichnisinhalte Cowrie anzeigt.

~~~sh
whoami
pwd
ls
exit
~~~

![Befehle in der simulierten Cowrie-Shell](../Screenshots/03-ssh-shell.png)

### 4.3 Protokolle und Fehlerbehebung

Beim Versuch, die JSON-Datei über `docker exec` und `sh -c` zu lesen, meldete Docker den folgenden Fehler:

~~~text
exec: "sh": executable file not found in $PATH
~~~

PowerShell hatte diese Meldung zunächst als JSON zu lesen versucht. Für die Auswertung habe ich deshalb die Container-Logs direkt mit `docker logs` abgerufen. Mit `Select-String` habe ich die relevanten Anmelde- und Befehlszeilen gefiltert.

~~~powershell
docker logs --tail 300 m182-cowrie 2>&1 |
  Select-String 'login attempt|CMD:|cowrie\.login\.(failed|success)|cowrie\.command\.input'
~~~

| Test | Beobachtung |
|---|---|
| Abgelehnte Anmeldung | Im Log ist der fehlgeschlagene Anmeldeversuch sichtbar. |
| Erfolgreiche Anmeldung | Im Log ist die erfolgreiche Anmeldung sichtbar. |
| Eingaben nach der Anmeldung | Das Log zeigt eingegebene Befehle aus der simulierten Shell. |

![Cowrie-Logs mit Anmeldeversuchen und Befehlen](../Screenshots/04-cowrie-logs.png)

## 5. Erkenntnisse und Fazit

Cowrie zeichnete sowohl abgelehnte als auch erfolgreiche SSH-Anmeldungen auf. Nach der erfolgreichen Anmeldung konnte ich in den Logs sehen, welche Befehle in der simulierten Shell eingegeben wurden. Damit lassen sich der Anmeldeversuch und die anschliessende Aktivität nachvollziehen.

In einem überwachten Netzwerk kann ein SSH-Honeypot auf unerwartete Zugriffe aufmerksam machen. Die aufgezeichneten Eingaben können bei der Untersuchung helfen, indem sie zeigen, welche Informationen jemand nach der Anmeldung gesucht hat.

## Quellen

- [M182 – Arbeitsauftrag Honeypots](https://gitlab.com/ch-tbz-it/Stud/m182/m182/-/blob/KES/auftraege/honeypots.md)
- [Cowrie – Docker-Installation](https://docs.cowrie.org/en/latest/docker/README.html)
- [Cowrie – Funktionsweise und Protokollierung](https://docs.cowrie.org/en/stable/README.html)
