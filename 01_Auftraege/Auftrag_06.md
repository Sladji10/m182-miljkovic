# M182 – Risikoanalyse

**Szenario:** Fiktives mittelständisches Unternehmen mit rund 50 Mitarbeitenden und einem Onlineshop.

## Aufgabe 1 – Risikobewertung

Die Risiken werden für den angenommenen Ausgangszustand qualitativ bewertet. Die beschriebenen Schwachstellen sind Annahmen für die Fallstudie. Die Bewertung ergibt sich aus dem Schnittpunkt von Eintrittswahrscheinlichkeit und Schweregrad in der Risikomatrix des Auftrags.

**C** steht für Vertraulichkeit, **I** für Integrität und **A** für Verfügbarkeit. **ALARP** bedeutet *As Low As Reasonably Practicable*. In diesem Bereich soll das Risiko so weit gesenkt werden, wie es mit vertretbarem Aufwand möglich ist.

| System | Bedrohung | Schwachstelle | Eintrittswahrscheinlichkeit | Schweregrad bei Eintritt | Betroffene Schutzziele (C / I / A) | Risikobewertung |
|---|---|---|---|---|---|---|
| **R1 · Öffentlicher Webserver** | Angreifende kompromittieren den Webshop und verändern Bestelldaten oder bringen den Shop zum Ausfall. | Eine aus dem Internet erreichbare Shop-Komponente hat ein verfügbares Sicherheitsupdate noch nicht erhalten. | wahrscheinlich | kritisch | **I**, **A** | **inakzeptabel** |
| **R2 · Interner Datenbankserver** | Angreifende lesen nach einem Einbruch in die Shop-Anwendung sensible Kundendaten in grossem Umfang aus. | Das Dienstkonto der Shop-Anwendung hat zu breite Leserechte auf Kundentabellen. | gelegentlich | katastrophal | **C** | **inakzeptabel** |
| **R3 · Mobiles Support-Notebook** | Nach einem Diebstahl erhält eine fremde Person Zugriff auf lokal gespeicherte Supportdaten. | Das ausgeschaltete Notebook besitzt keine vollständige Laufwerksverschlüsselung. | entfernt vorstellbar | kritisch | **C** | **ALARP** |

**Begründung der Einstufungen**

- **R1:** Der Webserver ist öffentlich erreichbar. Solange die bekannte Schwachstelle offen ist, stufe ich einen erfolgreichen Angriff als wahrscheinlich ein. Manipulierte Bestellungen oder ein Shop-Ausfall können das Tagesgeschäft erheblich beeinträchtigen.
- **R2:** Der Datenbankserver ist intern. Für dieses Szenario braucht es zuerst einen Einbruch in die Anwendung. Den Eintritt stufe ich deshalb als gelegentlich ein. Ein Verlust eines grossen Teils der sensiblen Kundendaten wäre wegen der Folgen für die Betroffenen und das Unternehmen katastrophal.
- **R3:** Ein Diebstahl mit anschliessendem Zugriff auf lokale Daten ist im mobilen Einsatz plausibel, für dieses Szenario aber seltener als die beiden anderen Fälle. Sensible Supportdaten können auch ohne Zugriff auf das interne Netz erheblichen Schaden verursachen.

## Aufgabe 2 – Massnahmendefinition

| System | Identifiziertes Risiko | Schutzmassnahme | Erwartete Wirkung |
|---|---|---|---|
| **Webserver** | **R1:** Kompromittierung des Shops über eine ungepatchte Komponente. | Das verfügbare Sicherheitsupdate nach einem kurzen Funktionstest zeitnah einspielen. Eine verantwortliche Person und Fristen für künftige Sicherheitsupdates festlegen. Den installierten Patchstand nach der Freigabe prüfen. | Die **Eintrittswahrscheinlichkeit** für diesen Angriffsweg sinkt, weil die bekannte Schwachstelle geschlossen wird. Der mögliche Schaden eines erfolgreichen Einbruchs über einen anderen Weg bleibt separat zu bewerten. |
| **Datenbankserver** | **R2:** Umfangreicher Abfluss sensibler Kundendaten über ein Shop-Dienstkonto mit zu breiten Rechten. | Dem Shop-Dienstkonto nur Zugriff auf die für den Shopbetrieb benötigten Daten geben. Administrative Konten und Dienstkonten trennen. Mit dem Dienstkonto prüfen, ob der Shop funktioniert und Zugriffe auf nicht benötigte Kundendaten abgelehnt werden. | Der **Schweregrad** eines Einbruchs über dieses Konto sinkt, weil weniger Daten erreichbar sind. Das Risiko eines Datenabflusses aus den weiterhin freigegebenen Bereichen bleibt bestehen. |

## Aufgabe 3 – Diskussion und Bewertung

### 1. Bei welchem System besteht der grösste Handlungsbedarf?

Beim **Webserver** besteht der grösste unmittelbare Handlungsbedarf. Die betroffene Komponente ist öffentlich erreichbar, und ein erfolgreicher Angriff ist im Szenario wahrscheinlich. Ein Vorfall könnte den Verkauf direkt unterbrechen und den Einstieg in weitere Systeme ermöglichen. Ich würde deshalb zuerst den Webserver patchen und parallel die Rechte des Shop-Dienstkontos reduzieren. Das Datenbankrisiko ist ebenfalls inakzeptabel, weil dort der potenzielle Schaden besonders hoch ist.

### 2. Was geschieht mit dem Risiko, wenn die Schwachstelle vollständig behoben wird?

Wenn die Schwachstelle vollständig behoben ist, fällt der auf ihr beruhende Angriffsweg weg. Beim Webserver kann die konkrete bekannte Lücke nach einem wirksamen Patch nicht mehr für dieses Szenario genutzt werden. Die Bedrohung durch Angriffe auf den Shop besteht weiterhin. Andere Angriffswege, etwa ein kompromittiertes Administratorkonto, müssen als eigene Szenarien bewertet werden. Der mögliche Schaden eines erfolgreichen Einbruchs über einen anderen Weg sinkt durch den Patch allein nicht automatisch.

### 3. Warum sind organisatorische Massnahmen wichtig?

Technische Kontrollen müssen dauerhaft gepflegt und im Alltag korrekt angewendet werden. Ein Patchprozess legt fest, wer Sicherheitsmeldungen prüft, Updates terminiert und die Installation kontrolliert. Eine Schulung hilft Mitarbeitenden, verdächtige Nachrichten und den Verlust eines Notebooks früh zu melden. Klare Zuständigkeiten ermöglichen es dem Unternehmen, rasch zu reagieren, beispielsweise ein betroffenes Konto zu sperren und den Vorfall zu untersuchen.

## Quellen

- [M182 – Arbeitsauftrag Risikoanalyse](https://gitlab.com/ch-tbz-it/Stud/m182/m182/-/blob/KES/auftraege/auftrag_risikoanalyse.md)
- [Risikograph – im Auftrag verwendete qualitative Risikomatrix](https://de.wikipedia.org/wiki/Datei:Risikograph.png)
