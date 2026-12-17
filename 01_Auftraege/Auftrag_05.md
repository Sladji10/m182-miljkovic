# IKT-Resilienz

**M182 · Auftrag IKT-Minimalstandard**

Die Antworten beziehen sich auf den 2018 eingeführten Schweizer IKT-Minimalstandard des BWL in der Revision vom Mai 2023.

## Allgemeine Fragen

### 1. Was bedeutet IKT-Resilienz?

IKT steht für Informations- und Kommunikationstechnologie. IKT-Resilienz ist die Fähigkeit einer Organisation, ihre wichtigen digitalen Dienste bei einem Cyberangriff oder einer technischen Störung möglichst aufrechtzuerhalten und ausgefallene Funktionen geordnet wiederherzustellen. Bei einem Stromversorger betrifft das beispielsweise die Systeme, mit denen er sein Netz überwacht und steuert.

### 2. Welche fünf Funktionen umfasst der IKT-Minimalstandard?

| Funktion | Bedeutung |
|---|---|
| **Identifizieren** (Identify) | Wichtige Systeme, Daten und Abhängigkeiten erfassen und ihre Risiken beurteilen. |
| **Schützen** (Protect) | Massnahmen wie Zugriffsbeschränkungen und Schulungen umsetzen, damit wichtige Dienste sicher betrieben werden können. |
| **Erkennen** (Detect) | Systeme überwachen und Auffälligkeiten oder Sicherheitsvorfälle feststellen. |
| **Reagieren** (Respond) | Einen Vorfall untersuchen, eindämmen und die zuständigen Personen informieren. |
| **Wiederherstellen** (Recover) | Betroffene Dienste wieder in Betrieb nehmen und die Wiederherstellung anhand der Erfahrungen verbessern. |

Quellen: [BWL, Management Summary und Teil 2](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=2) · [NIST, CSF 1.1 – Five Functions](https://www.nist.gov/cyberframework/csf-11-five-functions)

## IKT-Sicherheitsgrundsätze

### 3. Was steht in der Management Summary?

Je stärker lebenswichtige Dienste von vernetzten Systemen abhängen, desto grössere Folgen kann ein Ausfall haben. Das BWL stellt deshalb einen frei zugänglichen Leitfaden bereit. Er richtet sich vor allem an Geschäftsleitungen und IKT-Verantwortliche kritischer Infrastrukturen, eignet sich aber auch für andere Organisationen. Die Betreiber tragen die Verantwortung für den Schutz ihrer Systeme. Bei kritischen Infrastrukturen hat auch der Staat eine Schutzverantwortung.

Der Standard vermittelt zuerst Grundlagen und beschreibt danach 108 Massnahmen, die den fünf Funktionen zugeordnet sind. Mit einem Bewertungswerkzeug können Organisationen ihren Umsetzungsstand selbst prüfen oder extern beurteilen lassen. Die Ergebnisse helfen ihnen, Lücken zu erkennen und Massnahmen zu priorisieren. [BWL, Management Summary, S. 2](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=2)

## Einführung in den IKT-Minimalstandard

### 4. Wann müssen die IKT-Sicherheitsgrundsätze festgelegt werden?

Bereits zu Projektbeginn in der **Planungs- und Konzeptionsphase**. Das BWL formuliert den Zeitpunkt als Voraussetzung für die operative Umsetzung. Die Grundsätze müssen daher vor der Realisierung und spätestens vor dem Betrieb feststehen. [BWL, Abschnitt 1.5.1, S. 5](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=5)

### 5. Weshalb müssen sie so früh festgelegt werden?

Die Grundsätze legen fest, was geschützt werden soll, wie die Organisation vorgeht, wer verantwortlich ist und woran der Erfolg gemessen wird. Damit können Sicherheit, Zeit und Kosten in die Planung einfliessen. Beispielsweise lässt sich eine Trennung von Büro- und Produktionsnetz von Anfang an in die Architektur einbauen. Eine nachträgliche Trennung kann Umbauten und Betriebsunterbrüche verursachen. [BWL, Abschnitt 1.5.1, S. 5](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=5)

## Defense-in-Depth

### 6. Was bedeutet Defense-in-Depth?

Defense-in-Depth ist der abgestimmte Einsatz mehrerer Schutzschichten. Wenn eine Schutzmassnahme versagt, können weitere Kontrollen einen Angriff erkennen, seine Ausbreitung begrenzen oder die Wiederherstellung erleichtern. Beispiele für solche Schichten sind Zugriffskontrollen, getrennte Netzbereiche und Sicherheitsüberwachung. [BWL, Abschnitt 1.6.1, S. 6](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=6)

### 7. Wofür stehen ICS und APT?

| Abkürzung | Bedeutung |
|---|---|
| **ICS** | **Industrial Control Systems**. Industrielle Kontrollsysteme steuern oder überwachen physische Prozesse, etwa in einer Produktionsanlage oder einem Wasserwerk. |
| **APT** | **Advanced Persistent Threat**. Eine gezielte, längerfristige Cyberbedrohung, bei der ein Angreifer über längere Zeit an seinem Ziel arbeitet und beispielsweise versucht, einen Zugang aufrechtzuerhalten. |

[BWL, Abschnitt 1.6.2, S. 6](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=6)

### 8. Was bedeutet «lang unentdeckt bleiben»?

Im Abschnitt zu ICS bezieht sich die Formulierung auf Schwachstellen, die über längere Zeit vorhanden sind, bevor sie jemand bemerkt. Auch ein bereits erfolgter Einbruch kann erst deutlich später entdeckt werden. Dann besteht zwischen dem ersten Eindringen und der Entdeckung eine Zeitspanne, in der der Betreiber den Vorfall noch nicht untersuchen oder eindämmen kann. «Lang» bezeichnet hier keine feste Zahl von Tagen. [BWL, Abschnitt 1.6.2, S. 6](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=6)

### 9. Welche Angriffsmethoden sind für ICS typisch?

- Direkte Angriffe auf online erreichbare Steuerungssysteme mit dem Ziel, einen dauerhaften Fernzugang zu erlangen.
- Missbrauch gestohlener Zugangsdaten für bestehende Fernzugänge.
- Angriffe auf verwundbare Weboberflächen der Steuerung.
- Einschleusen von Schadsoftware über infizierte Datenträger oder angeschlossene Mobilgeräte.
- Angriffe auf die Büro-IT, zum Beispiel durch Phishing, mit anschliessendem Übergang ins Steuerungsnetz.

[BWL, Abschnitt 1.6.2, S. 6](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=6)

### 10. Welche Faktoren sind bei Defense-in-Depth für ICS zu berücksichtigen?

- Aufwand und Kosten, um ältere Anlagen abzusichern.
- Verbindungen zwischen Produktions- und Geschäftsnetzen.
- Betrieblicher Bedarf an Fernzugängen, beispielsweise für Wartung.
- Vertrauenswürdigkeit und Risiken der Lieferkette.
- Verfügbare Möglichkeiten, industrielle Kommunikationsprotokolle zu überwachen und zu schützen.
- Laufende Weiterbildung zu neuen Bedrohungen für industrielle Systeme.

[BWL, Abschnitt 1.6.2, S. 8](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=8)

## NIST Framework

### 11. Wofür steht NIST?

**NIST** steht für **National Institute of Standards and Technology**, das US-amerikanische Institut für Standards und Technologie. [NIST, Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)

### 12. Was ist das Ziel des NIST-Frameworks?

Das NIST Cybersecurity Framework hilft Organisationen, Cyberrisiken systematisch zu verstehen, zu bewerten, zu priorisieren und zu kommunizieren. Mit einer gemeinsamen Sprache können sie ihren aktuellen Sicherheitsstand mit dem angestrebten Stand vergleichen und daraus geeignete Verbesserungen ableiten. Die Wahl der Massnahmen richtet sich nach den Risiken und Bedürfnissen der Organisation. Die fünf Funktionen in Frage 2 beziehen sich auf den Schweizer Minimalstandard und entsprechen der Gliederung von NIST CSF 1.1. NIST CSF 2.0 ergänzt **Govern** als sechste Funktion. [BWL, Abschnitt 1.7, S. 13](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf#page=13) · [NIST, Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)

## Quellen

- [Bundesrat, Medienmitteilung zur Einführung des IKT-Minimalstandards](https://www.admin.ch/gov/de/start/dokumentation/medienmitteilungen.msg-id-71944.html)
- [Bund, Übersicht zu den IKT-Minimalstandards](https://www.ncsc.admin.ch/ncsc/de/home/infos-fuer/infos-it-spezialisten/themen/ikt-minimalstandards.html)
- [BWL, Minimalstandard zur Verbesserung der IKT-Resilienz, Revision Mai 2023](https://www.bwl.admin.ch/dam/bwl/de/dokumente/themen/ikt/ikt-minimalstandard-2023.pdf.download.pdf/IKT-Minimalstandard%20-%202023.pdf)

---

Sladjan Miljkovic · 17.12.2026 · IKT-Resilienz
