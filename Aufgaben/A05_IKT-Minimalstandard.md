# IKT-Resilienz

## Einleitung
In diesem Auftrag beschäftige ich mich mit dem **IKT-Minimalstandard** des Bundes. Das Bundesamt für wirtschaftliche Landesversorgung (BWL) hat ihn am 27. August 2018 vorgestellt. Er soll helfen, die Informations- und Kommunikationstechnik (IKT) besser gegen Cyberrisiken zu schützen, damit die Versorgung der Schweiz mit lebenswichtigen Gütern und Dienstleistungen sichergestellt bleibt.
---

## Allgemeine Fragen

### 1. Was bedeutet IKT-Resilienz?
- **IKT** = Informations- und Kommunikationstechnik (Netzwerke, Server, Software, Telefonie usw.)
- **Resilienz** = Widerstandsfähigkeit

IKT-Resilienz bedeutet also, dass die IT-Systeme einer Organisation Störungen und Angriffe aushalten können. Es geht nicht nur darum, Angriffe zu verhindern, sondern auch darum, **trotz eines Vorfalls weiterarbeiten zu können** und danach **möglichst schnell wieder in den Normalbetrieb zurückzukehren**.

Beispiel: Ein Unternehmen wird von Ransomware getroffen. Ist es resilient, erkennt es den Angriff früh, kann ihn eingrenzen und stellt die Systeme aus funktionierenden Backups wieder her.

### 2. Welche fünf Funktionen umfasst der IKT-Minimalstandard?
Der IKT-Minimalstandard ist nach den fünf Funktionen des NIST Cybersecurity Frameworks aufgebaut:

| Funktion | Englisch | Kurz erklärt |
|---|---|---|
| Identifizieren | Identify | Wissen, was man hat (Inventar, Risiken, Verantwortlichkeiten) |
| Schützen | Protect | Massnahmen zum Schutz umsetzen (Zugriffe, Schulung, Patches, Backups) |
| Detektieren | Detect | Angriffe und Auffälligkeiten erkennen (Monitoring, Logs) |
| Reagieren | Respond | Bei einem Vorfall richtig handeln (Notfallplan, Kommunikation) |
| Wiederherstellen | Recover | Systeme und Betrieb wiederherstellen und daraus lernen |

---

## Dokument: Minimalstandard zur Verbesserung der IKT-Resilienz

### 3. Management Summary (in eigenen Worten)
Der IKT-Minimalstandard ist **keine Pflicht**, sondern eine Empfehlung bzw. ein Leitfaden. Er ist vor allem für Betreiber von **kritischen Infrastrukturen** gedacht (z.B. Strom, Wasser, Verkehr), kann aber von jedem Unternehmen kostenlos verwendet werden. Zielgruppe sind IKT-Verantwortliche und die Geschäftsleitung.

Das Dokument besteht aus drei Teilen:
1. **Grundlagen:** Ein Nachschlagewerk zum Thema IKT-Sicherheit.
2. **Framework:** 108 konkrete Massnahmen, aufgeteilt auf die fünf Funktionen Identifizieren, Schützen, Detektieren, Reagieren und Wiederherstellen.
3. **Self-Assessment:** Ein Excel-Tool, mit dem ein Unternehmen selbst prüfen kann, wie gut es die Massnahmen schon umsetzt. Man kann sich auch von extern prüfen lassen (Audit) und sich mit anderen vergleichen (Benchmarking).

> Inzwischen ist der Standard für die Strom- und Gasbranche verpflichtend. Für alle anderen Branchen bleibt er eine Empfehlung.

---

## Einführung in den IKT-Minimalstandard

### 4. Wann müssen die IKT-Sicherheitsgrundsätze festgelegt werden?
Ganz am **Anfang**, also in der **Initialisierungs- bzw. Planungsphase**, bevor die IKT-Sicherheit konkret (operativ) umgesetzt wird. Im Dokument steht sinngemäss: Bevor ein Unternehmen IKT-Sicherheit umsetzen kann, muss es zuerst seine IKT-Grundsätze festlegen.

### 5. Begründung
Die Grundsätze sind die **Basis für alles, was danach kommt**. Sie beantworten vier Fragen:
- **Was** wird gemacht?
- **Wie** wird es gemacht?
- **Wer** ist dafür verantwortlich?
- **Wie** wird gemessen, ob es funktioniert?

Ohne diese Grundlage fehlen Regeln, Prozesse, Verantwortlichkeiten und Messgrössen. Jeder würde Sicherheit anders umsetzen und man könnte nicht überprüfen, ob die Massnahmen etwas bringen.

Dazu kommt: Sicherheit nachträglich einzubauen ist **teuer und oft schwierig**. Gerade bei Industrieanlagen (ICS) steht im Dokument, dass sich viele Kernelemente nachträglich kaum oder gar nicht absichern lassen. Wer die Sicherheit von Anfang an einplant, spart also Kosten und Aufwand.

---

## Defense-in-Depth

### 6. Was ist Defense-in-Depth?
Defense-in-Depth heisst so viel wie **„gestaffelte Verteidigung“**. Statt sich auf eine einzige Schutzmassnahme zu verlassen, setzt man **mehrere Schutzschichten** ein, die zusammenarbeiten. Die Idee stammt aus dem Militär: Mehrere Verteidigungslinien sind schwerer zu überwinden als eine einzige.

Fällt eine Schicht aus oder wird überwunden, greift die nächste. Beispiel aus der Praxis:

```
Firewall → Netzwerksegmentierung (VLANs) → Virenschutz/EDR → Benutzerrechte (least privilege)
→ Verschlüsselung → Monitoring → Backups → Schulung der Mitarbeitenden
```

Wichtig ist auch, dass die Massnahmen nicht nur Technik betreffen, sondern auch **Personen, Prozesse, Daten und Geräte**. Zudem müssen sie laufend überwacht und an neue Bedrohungen angepasst werden.

### 7. Was bedeuten ICS und APT?
- **ICS – Industrial Control Systems** (industrielle Kontrollsysteme): Systeme, die Anlagen und Industrieprozesse steuern und überwachen, z.B. Sensoren, Steuerungen, Leitstellen. Oft wird auch der Begriff **SCADA** dafür verwendet.
- **APT – Advanced Persistent Threat** (fortgeschrittene, andauernde Bedrohung): Ein gezielter, gut geplanter Angriff, bei dem sich ein Angreifer über lange Zeit unbemerkt im Netzwerk aufhält.

### 8. Was ist mit „lang unentdeckt bleiben“ gemeint?
Damit ist gemeint, dass **Schwachstellen oder Angreifer über eine lange Zeit (oft Monate) im System sind, ohne dass es jemand bemerkt**. Gründe dafür sind laut Dokument die komplexe Architektur von ICS. Zusätzlich laufen solche Anlagen oft viele Jahre ohne Updates und werden kaum überwacht.

In dieser Zeit kann ein Angreifer in Ruhe Informationen sammeln, sich weiter im Netzwerk ausbreiten und den Angriff vorbereiten. Genau das macht einen APT so gefährlich.

### 9. Typische ICS-Angriffsmethoden
- Angriffe aus dem **Internet** auf ICS, die online erreichbar sind, um einen dauerhaften Fernzugriff zu bekommen
- **Fernzugriffe mit gestohlenen Zugangsdaten**
- Ausnutzen von **Schwachstellen im Webinterface** der Anlage
- **Malware über Datenträger** einschleusen (z.B. USB-Sticks oder Smartphones)
- Angriffe auf die **Büro-IT** (z.B. Phishing, Drive-by-Download), um von dort über Schnittstellen ins ICS-Netz zu gelangen

### 10. Faktoren bei der Anwendung von Defense-in-Depth
- **Kosten**, um alte Systeme nach heutigen Anforderungen abzusichern
- Der Trend, ICS mit dem **Firmennetzwerk zu verbinden**
- **Fernzugriffe** für Benutzer (in der IT und im ICS)
- **Vertrauen in die Lieferkette** (Supply Chain), also in Hersteller und Dienstleister
- Moderne Möglichkeiten zur **Überwachung und zum Schutz ICS-spezifischer Protokolle**
- **Aktuelles Fachwissen** über neue Bedrohungen gegen ICS

---

## NIST Framework

### 11. Was steckt hinter NIST?
**NIST = National Institute of Standards and Technology.** Das ist eine Behörde der USA, die Standards und Richtlinien veröffentlicht, unter anderem im Bereich IT-Sicherheit. Das bekannteste davon ist das **NIST Cybersecurity Framework (CSF)**, auf dem der IKT-Minimalstandard aufbaut.

### 12. Was ist das Ziel des NIST-Frameworks?
Das Ziel ist, Betreibern von kritischen Infrastrukturen und anderen Organisationen ein **Werkzeug** zu geben, mit dem sie ihre Widerstandsfähigkeit gegen IT-Risiken **selbständig verbessern** können. Das Framework ist:
- **risikobasiert** – man schützt zuerst, was am wichtigsten ist
- **technologieneutral** – es schreibt keine bestimmten Produkte vor
- **auf bestehenden Standards aufgebaut** (z.B. ISO 27001)

Zusätzlich gibt es vier **Implementation Tiers**, mit denen man den eigenen Reifegrad einschätzen kann, von Tier 1 (partiell) bis Tier 4 (dynamisch/adaptiv).

---

## Quellen
- [IKT-Minimalstandard Medienmitteilung](https://www.admin.ch/gov/de/start/dokumentation/medienmitteilungen.msg-id-71944.html)
- [IKT-Minimalstandard Dokumentation](https://www.ncsc.admin.ch/ncsc/de/home/infos-fuer/infos-it-spezialisten/themen/ikt-minimalstandards.html) – daraus das Dokument „Minimalstandard zur Verbesserung der IKT-Resilienz“

---