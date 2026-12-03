# Aufgabe 3 – Monitoring mit wazuh

**Modul 182** · **Stufe:** A

---

## 1. Setup

Ich habe alles in VMware Workstation aufgebaut. Alle VMs sind im NAT-Netz.

| System | Rolle | IP |
|---|---|---|
| wazuh-OVA (v4.14.11) | Server + Dashboard | 192.168.3.130 |
| DAVID-WIN (Windows 11) | Mein PC mit Agent | Host |
| UBUNTU-WEB (Ubuntu 26.04) | Server mit Agent | 192.168.3.129 |
| Kali | Angreifer | NAT |

![image](/images/A03_wazuh_webinterface.png)

---

## 2. Stufe B – Installation

1. wazuh-OVA in VMware importiert und auf NAT gestellt.
2. Dashboard unter `https://192.168.3.130` geöffnet.
3. Agent auf meinem PC über *Deploy new agent* installiert.
4. Ports 1514 und 1515 mit `Test-NetConnection` getestet → beide ok.

![image](/images/A03_david_win-agent_installed_active.png)

### Was wazuh über meinen PC zeigt

| Kachel | Ergebnis |
|---|---|
| Configuration Assessment | CIS Windows 11 Policy, Score **23 %** (113 Passed, 361 Failed) |
| File Integrity Monitoring | Noch keine Events |
| Malware Detection | Nichts gefunden |
| MITRE ATT&CK | 1 Alarm (Defense Evasion), kam von der Agent-Installation |
| Threat Hunting | 492 Events, keine kritischen Alarme |
| Vulnerability Detection | **1'072 Schwachstellen** (118 Critical, 625 High). Am meisten bei Firefox und Wireshark |

![image](/images/A03_configuration_assessment_cis.png)

![image](/images/A03_vulnerability_detection.png)

![image](/images/A03_file_integrity_monitoring.png)

![image](/images/A03_mitre_attack.png)

![image](/images/A03_malware_detection.png)

---

## 3. Stufe I – Härtung

### Configuration Assessment
Ich bin die fehlgeschlagenen Checks durchgegangen und habe diese umgesetzt:

| Check | Massnahme |
|---|---|
| 26000–26003 | Passwortregeln (Länge 14, Verlauf 24, Mindestalter 1 Tag) |
| 26005–26007 | Konto sperren nach 5 Fehlversuchen |
| 26172 | SMBv1 deaktiviert |
| 26083 | OpenSSH-Server deaktiviert (brauche ich nicht) |
| 26301–26303 | Autoplay / AutoRun deaktiviert |

**Nicht umgesetzt:**
- *Irrelevant:* Einstellungen für Active Directory, RDP und Smartcards. Habe ich alles nicht.
- *Bewusst nicht:* Drucker-Dienst aus, Bluetooth/Kamera aus, Microsoft-Konto blockieren. Das brauche ich im Alltag.

**Aufgefallen:** Ich melde mich mit einem Microsoft-Konto und PIN an. Die Passwortregeln gelten nur für lokale Konten, also nicht für mein eigenes.

**Ergebnis:** Score von **23 % auf 26 %**.


### Vulnerability Detection
Mit `winget upgrade --all` habe ich **42 Updates** installiert.

![image](/images/A03_winget_update_available.png)

---

## 4. Stufe I – wazuh konfigurieren

### Werkzeugwahl
Für einen Webserver nehme ich wazuh, weil es Logs, Konfiguration und Schwachstellen in einem Tool prüft und automatisch reagieren kann.

Andere Tools wären besser für:
- **Zabbix:** wenn nur die Verfügbarkeit wichtig ist
- **Suricata:** wenn man den Netzwerkverkehr überwachen will
- **Velociraptor:** wenn man nach einem Angriff Spuren sichern muss

### 1. SCA-Policy
- **Windows:** Policy ist für Enterprise, ich habe Education. Passt trotzdem, weil Education auf Enterprise basiert.
- **Ubuntu 26.04:** Es gab keine passende Policy, darum wurde nichts gescannt. Ich habe die Policy für **Ubuntu 24.04** heruntergeladen und die Version im File auf 26.04 angepasst. Danach lief der Scan: Score **54 %**.

![image](/images/A03_ubuntu_assessment_score.png)

### 2. Alarmschwelle
`log_alert_level` von **3 auf 5** gesetzt.

- Zu tief: zu viele Alarme, wichtige gehen unter.
- Zu hoch: man verpasst frühe Warnungen.

Problem bei mir: Die Meldung, dass die Active Response eine IP gesperrt hat, hat Level 3. Die sehe ich jetzt im Dashboard nicht mehr.

![image](/images/A03_ossec_conf_before.png)

![image](/images/A03_ossec_conf_after.png)

### 3. Eigene Regel

```xml
<group name="local,sshd,">
  <rule id="100100" level="10" frequency="5" timeframe="60">
    <if_matched_sid>5710</if_matched_sid>
    <same_source_ip />
    <description>Eigene Regel: 5 fehlgeschlagene SSH-Logins in 1 Min. von $(srcip)</description>
    <group>authentication_failures,</group>
  </rule>
</group>
```

- **5 Versuche:** 2–3 Fehlversuche sind normal (Tippfehler).
- **1 Minute:** So schnell probiert nur ein Skript.
- **Level 10:** Über meiner Schwelle, also gibt es sicher einen Alarm.

**Test:** Von Kali aus mehrmals mit einem falschen Benutzer per SSH angemeldet. Die Regel 100100 hat ausgelöst.

![image](/images/A03_wazuh_login_attempts.png)

### 4. Active Response

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100100</rules_id>
  <timeout>180</timeout>
</active-response>
```

Beim nächsten Angriff wurde die Kali-IP für 3 Minuten gesperrt. Kontrolliert mit `sudo iptables -L -n`.

**HIDS → HIPS:** Solange wazuh nur alarmiert, ist es ein HIDS. Sobald es die IP selbst sperrt, ist es ein HIPS.

![image](/images/A03_iptables.png)

### KI-Log

| Was | Entscheidung |
|---|---|
| Werte für die Regel | Von der KI übernommen, Zeitraum aber selbst von 120 auf 60 Sekunden geändert |
| Erste Regel mit `if_matched_group` | Verworfen. Hat im Test nie ausgelöst. Mit `if_matched_sid 5710` ging es. |

Nachteil der neuen Version: Sie erkennt nur Logins mit Benutzern, die es nicht gibt.

---

## 5. Stufe A – Grenzen

1. **Nur Geräte mit Agent:** Drucker, Handys oder private Geräte ohne Agent sieht wazuh nicht.
2. **Echte Zugangsdaten:** Wenn sich ein Angreifer mit einem gestohlenen Passwort richtig anmeldet, gibt es keinen Fehlversuch. Meine Regel merkt nichts.

---

## 6. Reflexion

**1. Angriffsszenarien**
- Grenze 1: Ein Angreifer greift einen Drucker im Netz an. wazuh merkt nichts, weil dort kein Agent ist.
- Grenze 2: Jemand gibt sein Passwort auf einer Phishing-Seite ein. Der Angreifer loggt sich normal ein.

**2. Zusatzmassnahmen**

| | MFA (technisch) | Phishing-Schulung (organisatorisch) |
|---|---|---|
| Lücke | Grenze 2 | Grenze 2 |
| Wirkung | Passwort allein reicht nicht mehr | Mitarbeiter erkennen Phishing eher |
| Nachteil | Aufwand, Benutzer können sich aussperren | Kostet Zeit und Geld, muss wiederholt werden |

**3. Warum reicht ein Tool nicht?**
Jedes Tool hat Lücken, das habe ich selbst gesehen. Nach **Defense-in-Depth** braucht es mehrere Schichten: Firewall, Härtung, Monitoring, MFA und geschulte Mitarbeiter. Fällt eine Schicht aus, fängt die nächste es auf.

**4. KI**
Die erste Regel der KI hat nicht funktioniert. Erst der Test hat das gezeigt. Darum muss man jede Regel selbst testen.

---

## 7. Fazit
wazuh war einfach zu installieren und hat viel gezeigt, vor allem veraltete Software. Nicht jede CIS-Empfehlung passt auf meinen PC. Die eigene Regel hat erst beim zweiten Versuch funktioniert. Gelernt habe ich: Ein Tool muss man testen, sonst weiss man nicht, ob es wirklich schützt.