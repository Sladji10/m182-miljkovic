# M182 – Monitoring der Endpunkte mit Wazuh

**Modul:** M182  
**Auftrag:** Monitoring mit Wazuh  
**Datum:** 03.12.2026  
**Angestrebte Stufe:** D1A  

## Inhaltsverzeichnis

- [1. Ausgangslage und Ziel](#1-ausgangslage-und-ziel)
- [2. Testumgebung und Installation](#2-testumgebung-und-installation)
- [3. Dashboard und Härtung](#3-dashboard-und-härtung)
- [4. Wazuh auf meine Situation konfigurieren](#4-wazuh-auf-meine-situation-konfigurieren)
- [5. Grenzen und Reflexion](#5-grenzen-und-reflexion)
- [6. Fazit](#6-fazit)

## 1. Ausgangslage und Ziel

Ich habe Wazuh als zentrales Monitoring für meinen Windows-PC eingerichtet. Ich wollte herausfinden, welche Daten der Agent sammelt, wie ich Härtungsmassnahmen anhand konkreter Befunde überprüfen kann und wie ein Windows-Ereignis über eine eigene Regel eine automatische Reaktion auslöst.

## 2. Testumgebung und Installation

| Komponente | Konfiguration |
|---|---|
| Host | Windows 11 Pro, Build 10.0.26300.9911 |
| Docker | Docker Desktop 4.101.0, Engine 29.10.1, Compose v5.8.1 |
| Wazuh-Zentrale | Single-Node-Stack mit Manager, Indexer und Dashboard, Version 4.14.11 |
| Dashboard | `https://localhost:8443` |
| Agent | `m182-windows`, ID `001`, Version 4.14.11 |
| Agent-Verbindung | Manager-Adresse `127.0.0.1`, TCP-Ports 1514 und 1515 |

### Docker Desktop vorbereiten

Docker standen zuerst rund **6,7 GiB RAM** zur Verfügung. Ich setzte in `%USERPROFILE%\.wslconfig` unter `[wsl2]` den Wert `memory=9GB`. Nach `wsl --shutdown` und dem Neustart von Docker Desktop meldete `docker info` **8 CPUs** und rund **8,7 GiB RAM**. Der WSL-Kernelwert `vm.max_map_count` lag bereits bei **262144**.

### Wazuh-Zentrale installieren

~~~powershell
git clone --branch v4.14.11 --depth 1 https://github.com/wazuh/wazuh-docker.git wazuh-m182
Set-Location .\wazuh-m182\single-node
docker compose -f generate-indexer-certs.yml run --rm generator
Get-ChildItem .\config\wazuh_indexer_ssl_certs -Name
~~~

Der Generator meldete `find: command not found`. Die benötigten Zertifikate und Schlüssel lagen anschliessend im Zielverzeichnis. In der Compose-Datei band ich die veröffentlichten Ports an `127.0.0.1`: Dashboard auf Host-Port `8443`, Manager auf `1514` und `1515`. Die Host-Freigaben für Indexer, Manager-API und Syslog entfernte ich. Die internen Verbindungen zwischen den Komponenten laufen über das Docker-Netz.

~~~powershell
docker compose config --quiet
docker compose up -d
docker compose ps
~~~

![Wazuh-Dienste und lokale Portbindungen](../Screenshots/30.png)

Ich öffnete das Dashboard über `https://localhost:8443`. Für das lokale Labor verwendete ich die selbstsignierten Zertifikate.

![Wazuh-Dashboard nach der Installation](../Screenshots/31.png)

### Windows-Agent installieren

Im Dashboard wählte ich **Deploy new agent**, Windows, Version **4.14.11**, Manager-Adresse `127.0.0.1` und Agent-Name `m182-windows`. Der erste MSI-Versuch lieferte Exitcode `1603`. Im Installationslog stand Fehler `1925` wegen fehlender Administratorrechte. In einer PowerShell mit Administratorrechten wurde die Installation mit Exitcode `0` abgeschlossen.

~~~powershell
$installer = Join-Path $env:TEMP 'wazuh-agent-4.14.11-1.msi'
Invoke-WebRequest -Uri 'https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi' -OutFile $installer
Start-Process msiexec.exe -ArgumentList "/i `"$installer`" /qn /norestart WAZUH_MANAGER=127.0.0.1 WAZUH_AGENT_NAME=m182-windows" -Wait
Start-Service WazuhSvc
Get-Service WazuhSvc
~~~

Der Dienst lief und der Agent erschien im Dashboard als **Active**.

![MSI-Exitcode 0 und laufender Windows-Dienst WazuhSvc](../Screenshots/32.png)

![Aktiver Windows-Agent m182-windows](../Screenshots/33.png)

## 3. Dashboard und Härtung

| Ansicht | Beobachtung |
|---|---|
| Endpoints | Agentenstatus, Betriebssystem, IP-Adresse und Versionsnummer |
| IT Hygiene | Installierte Pakete mit Versionsnummern sowie System- und Prozessdaten |
| Configuration Assessment | Ergebnisse einzelner Konfigurationsprüfungen und Score der Richtlinie |
| Vulnerability Detection | Schwachstellen nach Paket, installierter Version, CVE und Schweregrad |
| Threat Hunting | Live-Alarm meiner eigenen Regel mit Agent, Zeitstempel und Regel-Level |

### Massnahme 1 – Kennwortchronik aktivieren

Wazuh verwendete **CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0**. Die Richtlinie passt zur Betriebssystemfamilie Windows 11. Da mein Gerät die Edition **Pro** verwendet, habe ich die Anwendbarkeit der ausgewählten Einstellung geprüft. Die lokale Kennwortchronik steht auch auf Windows 11 Pro zur Verfügung. Ich behielt die aktive Richtlinie bei. Von 482 Prüfungen waren beim ersten Lauf 10 als **Not applicable** gekennzeichnet. Für weitere Änderungen würde ich jeweils prüfen, ob das betreffende Feature und die Empfehlung für meinen PC relevant sind.

![Ausgangsscan mit fehlgeschlagenem Check 26000](../Screenshots/34.png)

Ich setzte die lokale Kennwortchronik von **Keine** auf **24**. Dadurch wird die Wiederverwendung früherer lokaler Kennwörter bei Kennwortänderungen eingeschränkt. Nach einem Neustart des Agenten prüfte Wazuh die Einstellung erneut.

~~~powershell
net accounts
net accounts /uniquepw:24
net accounts
Restart-Service WazuhSvc
~~~

| Ergebnis | Vorher | Nachher |
|---|---:|---:|
| Check `26000` | Failed | Passed |
| Passed | 113 | 114 |
| Failed | 359 | 358 |
| Not applicable | 10 | 10 |
| Angezeigter Score | 23 % | 24 % |
| Scanende laut Dashboard | 13:55:09 | 14:01:36 |

![Erneuter Scan mit bestandenem Check 26000](../Screenshots/35.png)

### Massnahme 2 – Kritischen Git-Befund bearbeiten

Vulnerability Detection zeigte für den Agenten **91 Befunde**: 1 kritisch, 43 hoch, 31 mittel und 16 niedrig. Ich priorisierte **CVE-2024-32002** für **Git 2.43.0**. Git for Windows hatte die Schwachstelle bereits in Version **2.45.1** behoben.

![Schwachstellenübersicht des Windows-Agenten](../Screenshots/36.png)

![Kritischer Git-Befund CVE-2024-32002](../Screenshots/37.png)

~~~powershell
git --version
winget upgrade --id Git.Git --exact --source winget
git --version
~~~

PowerShell bestätigte **2.56.1.windows.1**. Windows führte Git unter `C:\Program Files\Git\` mit Version **2.56.1**. Nach einem neuen Syscollector-Scan zeigte **IT Hygiene → Software → Packages** ebenfalls nur einen Git-Treffer mit **2.56.1**. Bei der letzten Kontrolle der Schwachstellenliste wurde der frühere Befund für **2.43.0** weiterhin angezeigt. Damit ist das Update über Windows und das Wazuh-Softwareinventar bestätigt. Ob und wann der alte Befund aus der Schwachstellenliste verschwand, blieb offen.

![Erfolgreiche Aktualisierung auf Git 2.56.1](../Screenshots/38.png)

![Git 2.56.1 im Softwareinventar des Agenten](../Screenshots/39.png)

## 4. Wazuh auf meine Situation konfigurieren

### Werkzeugwahl für einen öffentlichen Webserver

Für einen öffentlich erreichbaren Unternehmenswebserver würde ich Wazuh einsetzen, um lokal verfügbare Webserver- und Systemlogs, Änderungen an wichtigen Dateien und installierte Software gemeinsam auszuwerten. Dadurch kann ich beispielsweise einen auffälligen Logeintrag mit Änderungen am betroffenen Server und seinem Patchstand vergleichen.

**Suricata** wäre geeigneter, wenn ich den Verkehr mehrerer Server von einem zentralen Netzpunkt aus auf auffällige Netzwerkaktivität prüfen müsste. Der Sensor braucht Sicht auf den betreffenden Verkehr. Bei verschlüsselten HTTPS-Verbindungen hängt die inhaltliche Sicht vom Messpunkt und vom Ort der TLS-Terminierung ab.

### Alarmschwelle festlegen

Ich änderte `log_alert_level` von **3** auf **5**. Dadurch werden nur Alarme ab Level 5 neu in die Alarmprotokolle geschrieben. Eine tiefere Schwelle erhöht den Sichtungsaufwand. Eine höhere Schwelle kann Hinweise ausblenden, die einzeln wenig auffällig sind und erst gemeinsam Bedeutung bekommen. Die E-Mail-Schwelle blieb bei 12. Nach dem ersten Neustart zeigte die Quelldatei bereits 5, die aktive Konfiguration aber weiterhin 3. Ich sicherte und korrigierte deshalb auch die aktive Datei `/var/ossec/etc/ossec.conf` und verifizierte den wirksamen Wert nach dem Neustart.

![Aktive Alarmschwelle auf Level 5](../Screenshots/40.png)

### Eigene Regel und KI-Review

Der Erstentwurf prüfte auf **Application** und den Testtext `M182-WAZUH-TEST` und war auf Level 7 eingestellt. Für XML-Gerüst und Alarmbeschreibung nutzte ich KI-Hilfe. Mein Review und die anschliessenden Tests führten zu folgenden Entscheidungen:

| Reviewpunkt | Entscheidung und Begründung |
|---|---|
| Ein anderes Programm könnte denselben Text schreiben. | Quelle `M182Lab` und Ereignis-ID `101` zusätzlich prüfen. So löst derselbe Text mit Ereignis-ID `102` meine Regel nicht aus. |
| Ein synthetischer Logtest trifft die Regel unter Umständen anders als ein Live-Ereignis. | Beide Testarten verwenden. Im Logtest wurde das Beispiel als `json` verarbeitet. Das empfangene Windows-Ereignis verwendete `windows_eventchannel`. |
| Der zunächst vorgeschlagene Live-Test mit `INFORMATION` blieb ohne Alarm. | Diesen Ansatz nach dem Test verwerfen. Ein `ERROR`-Kontrollereignis zeigte im Manager-Protokoll die tatsächlich greifende Standardregel `60602` auf Level 9. Darauf baute ich meine Regel auf. |
| Allgemeine Fehlerereignisse können auch ohne eigene Regel einen Standardalarm auslösen. | Beim Negativtest speziell auf Regel `100101` achten. Der Standardalarm für ID `102` allein ist kein Fehlalarm der eigenen Regel. |

~~~xml
<group name="m182,windows,">
  <rule id="100101" level="10">
    <if_sid>60602</if_sid>
    <field name="win.system.providerName">^M182Lab$</field>
    <field name="win.system.eventID">^101$</field>
    <field name="win.eventdata.data">^M182-WAZUH-TEST</field>
    <description>M182: Testereignis im Windows-Anwendungsprotokoll erkannt.</description>
  </rule>
</group>
~~~

Ich kopierte die Regel nach `/var/ossec/etc/rules/m182_rules.xml`, prüfte sie mit `/var/ossec/bin/wazuh-analysisd -t` und startete den Manager neu. Anschliessend erzeugte ich die beiden Testereignisse in Windows:

~~~powershell
eventcreate.exe /L APPLICATION /T ERROR /SO M182Lab /ID 102 /D "M182-WAZUH-TEST LIVE-04"
eventcreate.exe /L APPLICATION /T ERROR /SO M182Lab /ID 101 /D "M182-WAZUH-TEST LIVE-04"
~~~

| Test | Beobachtetes Ergebnis |
|---|---|
| Negativtest, ID `102` | Standardregel `60602`, Level 9 |
| Positivtest, ID `101` | Eigene Regel `100101`, Level 10. In Threat Hunting erschien ein Treffer für `m182-windows`. |

![Live-Alarm in Threat Hunting](../Screenshots/wazuh-testalarm.png)

### Active Response konfigurieren und testen

Ich legte `m182-response.py` im Manager unter `/var/ossec/active-response/bin/` ab und machte es mit Rechten `750` ausführbar. Das Skript liest den Alarm als JSON, prüft den Befehl `add` und die Regel-ID `100101`. Bei Übereinstimmung schreibt es Zeitstempel, Agent und Regel-ID ins Active-Response-Log. Die Aktion läuft einmalig auf dem Manager.

~~~xml
<command>
  <name>m182-response</name>
  <executable>m182-response.py</executable>
  <timeout_allowed>no</timeout_allowed>
</command>
<active-response>
  <disabled>no</disabled>
  <command>m182-response</command>
  <location>server</location>
  <rules_id>100101</rules_id>
</active-response>
~~~

Nach der Konfigurationsprüfung mit `/var/ossec/bin/wazuh-execd -t` und dem Neustart löste ich die Aktion aus:

~~~powershell
eventcreate.exe /L APPLICATION /T ERROR /SO M182Lab /ID 101 /D "M182-WAZUH-TEST ACTIVE-RESPONSE"
docker compose exec -T wazuh.manager grep -F 'M182-ACTIVE-RESPONSE' /var/ossec/logs/active-responses.log
~~~

Das Log bestätigte die Aktion für Regel `100101` und Agent `m182-windows` um **14:07:02 UTC**. Die Regel erkennt das Ereignis und erfüllt damit die **HIDS-Funktion**. Meine Active Response schreibt automatisch einen Nachweis. Eine **HIPS-Funktion** entsteht, wenn die Reaktion tatsächlich in den Ablauf eingreift, beispielsweise indem sie eine Verbindung blockiert. Eine solche Blockierung war nicht Teil meines Labortests. Nach der Regelanalyse deaktivierte ich das temporäre Ereignisarchiv wieder und bestätigte nach dem Neustart `<logall_json>no</logall_json>`.

Der folgende Auszug stammt direkt aus dem Active-Response-Protokoll:

~~~json
{"time": "2026-12-03T14:07:02.223725+00:00", "action": "M182-ACTIVE-RESPONSE", "rule": "100101", "agent": "m182-windows"}
~~~

## 5. Grenzen und Reflexion

### 5.1 Zwei Grenzen und konkrete Szenarien

1. **Sicht auf den überwachten Endpunkt:** Mein Agent überwacht einen Windows-PC. Wenn ein fremdes Gerät im gleichen Netz mehrere Drucker scannt und meinen PC dabei nicht kontaktiert, erhält dieser Agent keine passenden Ereignisse.
2. **Gültige Anmeldungen nach Phishing:** Angenommen, ein Angreifer erlangt Zugangsdaten über eine gefälschte Anmeldeseite und meldet sich anschliessend regulär an. Ein gültiger Login allein zeigt meinem Setup nicht, wer dahintersteht. Meine eigene Laborregel überwacht nur die definierte Kombination aus Quelle, Ereignis-ID und Testtext.

### 5.2 Technische und organisatorische Ergänzung

| Massnahme | Lücke und erwartete Wirkung | Nachteile und Aufwand |
|---|---|---|
| **Technisch: Suricata an einem geeigneten Netzwerk-Messpunkt** | Ergänzt die Endpunktsicht. Sichtbare Scanmuster zwischen Geräten können gemeldet werden, auch wenn kein Agent auf den betroffenen Druckern läuft. | Geeigneten Messpunkt einrichten und Regeln pflegen. Legitime Inventarscans können Fehlalarme erzeugen. Verschlüsselung kann die Analyse einschränken. |
| **Organisatorisch: Phishing-Schulung mit einfachem Meldeweg** | Mitarbeitende sollen verdächtige Nachrichten und mögliche Zugangsdatenabflüsse früh melden. Das ermöglicht eine Kontoprüfung und gegebenenfalls das Sperren betroffener Zugänge, auch wenn ein Login keinen Alarm auslöst. | Schulung und Wiederholungen kosten Arbeitszeit. Mitarbeitende müssen den Meldeweg kennen. Meldungen benötigen eine zuständige Person für die Bearbeitung. |

### 5.3 Defense-in-Depth

Softwareupdates und passende Systemeinstellungen verringern die Angriffsfläche. Wazuh, ein Netzwerksensor und ein organisatorischer Meldeweg liefern Hinweise aus unterschiedlichen Quellen. Fällt eine Schutzschicht aus oder bleibt ein Ereignis dort unsichtbar, können andere Schichten weiterhin zur Erkennung, Begrenzung oder Untersuchung beitragen. Die einzelnen Massnahmen brauchen klare Zuständigkeiten und regelmässige Überprüfung.

### 5.4 Reflexion zum KI-Review

Das Review machte mich auf den möglichen Fehlalarm durch denselben Testtext aus einer anderen Anwendung aufmerksam. Ich übernahm die Einschränkung auf Quelle und Ereignis-ID. Der Negativtest zeigte, dass ID `102` meine eigene Regel nicht auslöste. Den anfänglichen Ansatz mit einem `INFORMATION`-Ereignis verwarf ich nach dem erfolglosen Live-Test. Der Test mit einem echten `ERROR`-Ereignis und der beobachteten Standardregel `60602` bestätigte schliesslich die Verarbeitung im laufenden System.

## 6. Fazit

Wazuh war für mich besonders nützlich, weil ich eine konkrete Systemeinstellung vor und nach der Änderung im Dashboard vergleichen konnte. Beim Git-Update habe ich gelernt, dass Softwareinventar und Schwachstellenliste unterschiedliche Aktualisierungsstände zeigen können. Der Live-Test zeigte mir ausserdem, warum eine gültige XML-Datei und ein erfolgreicher Logtest allein den Betrieb noch nicht bestätigen. Erst das echte Windows-Ereignis, der sichtbare Dashboard-Alarm und der automatisch geschriebene Logeintrag belegten die ganze Verarbeitungskette.

## Quellen

- [M182 – Arbeitsauftrag Monitoring der Endpunkte mit Wazuh](https://gitlab.com/ch-tbz-it/Stud/m182/m182/-/blob/KES/auftraege/monitoring_mit_wazuh.md)
- [Wazuh – Docker-Installation](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
- [Wazuh – Windows-Agent](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
- [Microsoft – Kennwortchronik](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/enforce-password-history)
- [Git for Windows – Release Notes](https://github.com/git-for-windows/build-extra/blob/main/ReleaseNotes.md)
- [Wazuh – Alarmschwellen](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/alerts.html)
- [Wazuh – Eigene Regeln](https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html)
- [Wazuh – Active Response](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/how-to-configure.html)
