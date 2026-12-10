# Auftrag: Risikoanalyse in einem fiktiven Unternehmensumfeld

## Ausgangslage

Ich bin in diesem Auftrag IT-Sicherheitsbeauftragter in einem KMU mit ca. 50 Mitarbeitenden. Die Firma betreibt einen Onlineshop, einen internen Datenbankserver mit Kundendaten und hat Support-Mitarbeitende, die mit Notebooks unterwegs sind und per VPN ins interne Netz verbinden.

Ich habe für jedes System zwei Risiken angeschaut, die ich realistisch finde. Die Bewertung habe ich mit der Risikomatrix von Wikipedia (Risikograph) gemacht: Eintrittswahrscheinlichkeit (Zeile) und Schweregrad (Spalte) ergeben zusammen das Feld *inakzeptabel*, *ALARP* oder *akzeptabel*.

> **ALARP** = "As Low As Reasonably Practicable". Das Risiko wird nur akzeptiert, wenn eine weitere Reduktion unverhältnismässig viel kosten würde.

---

## Aufgabe 1: Risikoanalyse für drei Systeme

| # | System | Bedrohung | Schwachstelle | Eintrittswahrscheinlichkeit | Schweregrad | Schutzziele | Risikobewertung |
|---|--------|-----------|---------------|-----------------------------|-------------|-------------|-----------------|
| 1 | Webserver (Onlineshop) | Angreifer nutzt eine bekannte Lücke im Shop aus (z. B. SQL-Injection) und liest Kundendaten aus oder verändert Preise/Inhalte | Shop-Software und Plugins werden nicht regelmässig aktualisiert, keine Web Application Firewall | wahrscheinlich | katastrophal | C, I | **inakzeptabel** |
| 2 | Webserver (Onlineshop) | DDoS-Angriff legt den Shop lahm | Nur ein Server, kein DDoS-Schutz beim Provider, keine Redundanz | gelegentlich | kritisch | A | **ALARP** |
| 3 | Datenbankserver | Unbefugter Zugriff auf Kundendaten (durch Mitarbeitende oder ein gestohlenes Konto) | Zu weit gefasste Berechtigungen, gemeinsames Admin-Konto, Zugriffe werden nicht protokolliert | gelegentlich | katastrophal | C, I | **inakzeptabel** |
| 4 | Datenbankserver | Datenverlust durch Ransomware oder Hardwaredefekt | Backups liegen im selben Netz und werden nie mit einem Restore getestet | entfernt vorstellbar | katastrophal | I, A | **ALARP** |
| 5 | Notebook Support | Notebook wird gestohlen oder geht im Zug verloren | Keine Festplattenverschlüsselung (z. B. BitLocker), lokale Kopien von Kundendaten | gelegentlich | kritisch | C | **ALARP** |
| 6 | Notebook Support | Phishing-Mail → Zugangsdaten oder Malware, Angreifer kommt über das VPN ins interne Netz | VPN nur mit Benutzername/Passwort (kein MFA), Mitarbeitende kaum sensibilisiert | wahrscheinlich | kritisch | C, I, A | **inakzeptabel** |

**Kurze Begründungen zu den Einschätzungen:**

- **#1:** Der Webserver ist öffentlich im Internet erreichbar und wird ständig automatisiert gescannt. Wenn Updates fehlen, ist ein Angriff deshalb wahrscheinlich. Weil Kundendaten betroffen sind (Datenschutz, Imageschaden), ist der Schaden katastrophal.
- **#2:** Ein Ausfall des Shops kostet Umsatz, Daten gehen aber keine verloren. Darum "kritisch" und nicht "katastrophal".
- **#3:** Der Server ist intern und nicht direkt vom Internet erreichbar, darum nur "gelegentlich". Der Schaden wäre aber sehr gross.
- **#4:** Ein Totalverlust ist eher selten, wäre ohne funktionierendes Backup aber für die Firma existenzbedrohend.
- **#5:** Das Notebook ist ständig unterwegs, ein Verlust kommt also vor. Betroffen ist vor allem die Vertraulichkeit.
- **#6:** Phishing ist einer der häufigsten Angriffswege. Über das VPN wäre der Angreifer direkt im internen Netz und damit auch nahe am Datenbankserver.

---

## Aufgabe 2: Massnahmendefinition

Ich habe die zwei Risiken gewählt, die als *inakzeptabel* bewertet sind und für mich am wahrscheinlichsten eintreten: **#1 (Webserver)** und **#6 (Notebook / VPN)**.

| System | Identifiziertes Risiko | Schutzmassnahme | Erwartete Wirkung |
|--------|------------------------|-----------------|-------------------|
| Webserver (Onlineshop) | #1: Ausnutzen bekannter Lücken im Shop → Datenabfluss / Manipulation | - Patch-Management: Shop, Plugins und OS mind. monatlich aktualisieren, kritische Updates sofort<br>- Web Application Firewall (WAF) vor dem Shop<br>- Regelmässiger Vulnerability Scan<br>- Shop-Datenbankbenutzer nur mit minimalen Rechten | **Eintrittswahrscheinlichkeit** sinkt stark (bekannte Lücken sind geschlossen, Angriffe werden von der WAF gefiltert). Durch minimale Rechte sinkt auch der **Schweregrad**, falls doch etwas passiert. Ziel: von *wahrscheinlich* auf *unwahrscheinlich* → ALARP. |
| Notebook Support | #6: Phishing → gestohlene Zugangsdaten → Angreifer im internen Netz via VPN | - MFA für den VPN-Zugang<br>- Regelmässige Awareness-Schulungen inkl. Phishing-Tests<br>- EDR/Antivirus zentral verwaltet<br>- VPN-Benutzer nur in die Netze lassen, die sie für den Support brauchen (Firewall-Regeln) | Mit MFA bringen gestohlene Passwörter allein nichts mehr → **Eintrittswahrscheinlichkeit** sinkt. Durch die eingeschränkten Netze kommt ein Angreifer nicht bis zum Datenbankserver → **Schweregrad** sinkt. Ziel: ALARP oder akzeptabel. |

---

## Aufgabe 3: Diskussion und Bewertung

### 1. Wo ist der grösste Handlungsbedarf?

Den grössten Handlungsbedarf sehe ich beim **Webserver**. Er ist als einziges System direkt aus dem Internet erreichbar, also kann ihn jeder angreifen, und zwar rund um die Uhr. Fehlende Updates werden dort sehr schnell automatisiert ausgenutzt. Gleichzeitig hängt der Umsatz am Onlineshop und er verarbeitet Kundendaten. Wenn der Webserver kompromittiert wird, kann er ausserdem als Einstieg in Richtung Datenbank dienen.

Knapp dahinter kommt das **Notebook mit VPN**, weil es eine direkte Brücke von aussen ins interne Netz ist und der Mensch (Phishing) eine grosse Schwachstelle ist.

### 2. Was passiert, wenn die Schwachstelle behoben ist, die Bedrohung aber weiter besteht?

Die Bedrohung allein ist noch kein Risiko. Laut der Formel aus der Theorie (Risiko = Bedrohung × Schwachstelle × Schweregrad × Eintrittswahrscheinlichkeit) wird das Risiko kleiner, wenn die Schwachstelle wegfällt. Im Idealfall geht es sogar gegen null, denn der Angreifer versucht es zwar weiterhin, hat aber keine Lücke mehr, die er ausnutzen kann.

In der Praxis sinkt vor allem die **Eintrittswahrscheinlichkeit** und das Risiko rutscht in der Matrix nach unten (z. B. von *inakzeptabel* zu *akzeptabel*). Ganz verschwinden tut es aber selten, weil neue Schwachstellen dazukommen können (z. B. neue Lücken in der Software). Darum muss man die Risikoanalyse regelmässig wiederholen.

### 3. Warum braucht es auch organisatorische Massnahmen?

Technik allein reicht nicht, weil viele Angriffe über den Menschen laufen. Eine Firewall hilft nichts, wenn ein Mitarbeitender auf einen Phishing-Link klickt und sein Passwort eingibt. Organisatorische Massnahmen decken genau diese Lücken ab:

- **Schulungen / Awareness:** Mitarbeitende erkennen Phishing und melden verdächtige Mails.
- **Prozesse:** Technische Massnahmen werden zuverlässig umgesetzt, z. B. ein Patch-Prozess, damit Updates nicht vergessen gehen, oder ein Berechtigungsprozess beim Ein- und Austritt.
- **Klare Verantwortlichkeiten und Notfallplan:** Im Ernstfall weiss jeder, was zu tun ist, und der Schaden bleibt kleiner.

Technische und organisatorische Massnahmen ergänzen sich also: Die Technik muss richtig betrieben werden und die Menschen müssen sie richtig nutzen.

---

## Fazit

Durch die Risikoanalyse konnte ich sehen, dass nicht alle Systeme gleich gefährdet sind. Die grössten Risiken entstehen dort, wo ein System von aussen erreichbar ist (Webserver, VPN) und gleichzeitig eine einfache Schwachstelle hat (fehlende Updates, kein MFA). Mit der Matrix kann man gut begründen, wo man zuerst Geld und Zeit investieren sollte.