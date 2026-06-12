# 🏗️ App zur Bauwerksinspektion

Eine Full-Stack-Lösung für Baustelleninspektionen auf Basis der **Microsoft Power Platform**, die es Bauinspektoren ermöglicht, Mängel direkt über ihr mobiles Gerät zu erfassen, zu speichern und zu dokumentieren.

---

## 📋 Projektübersicht

Dieses Projekt digitalisiert den gesamten Prozess der Bauwerksinspektion:

* Mobile Datenerfassung mit **Power Apps**
* Automatische Fotoaufnahme und Speicherung über **SharePoint**
* Automatisierte Berichterstellung mit **Power Automate**
* Strukturierter Datenexport nach **Excel**

---

## 🏛️ Architektur

```text
Power Apps (Mobiles Frontend)
        ↓
SharePoint-Listen (Datenbank + Fotoanhänge)
        ↓
Power Automate (Automatisierungsworkflow)
        ↓
Excel Online (Berichte & Export)
```

---

## 🛠️ Verwendete Technologien

| Ebene             | Technologie          |
| ----------------- | -------------------- |
| Frontend          | Microsoft Power Apps |
| Datenbank         | SharePoint-Listen    |
| Speicher          | SharePoint-Anhänge   |
| Automatisierung   | Power Automate       |
| Berichterstellung | Excel Online         |

---

## 📱 Power Apps – Frontend

### Funktionen

* Mobile-First-Design für den Einsatz auf der Baustelle
* Bearbeitungsformular (Edit Form) mit Verbindung zur SharePoint-Liste `SiteInspections`
* Live-Kameravorschau mit Fotoaufnahme
* Ein-Klick-Übermittlung der Inspektionsdaten

### Formularfelder

| Feld                | Typ               | Beschreibung                              |
| ------------------- | ----------------- | ----------------------------------------- |
| ProjectName         | Text              | Name des Bauprojekts                      |
| ConstructionElement | Choice            | Zu prüfendes Bauelement                   |
| DefectPresent       | Toggle (Ja/Nein)  | Gibt an, ob ein Mangel festgestellt wurde |
| Comment             | Mehrzeiliger Text | Notizen des Inspektors                    |
| InspectionDate      | Datum             | Datum der Inspektion                      |
| Inspector           | Lookup            | Name des Inspektors                       |
| Status              | Choice            | Aktueller Status der Inspektion           |
| Attachments         | Anlage            | Foto des festgestellten Mangels           |


<img width="1047" height="730" alt="image" src="https://github.com/user-attachments/assets/6fac8be6-4929-4f0f-b27c-7fb1ad61bde4" />


## 🗄️ SharePoint – Datenbank

### Liste: `SiteInspections`

Speichert alle Inspektionsdatensätze einschließlich der zugehörigen Fotoanhänge.

<img width="1530" height="732" alt="image" src="https://github.com/user-attachments/assets/1259cdca-1bec-43d2-a9e1-555f0bd7a474" />


## ⚡ Power Automate – Automatisierungsworkflow

Der Workflow wird automatisch ausgelöst, sobald eine neue Inspektion eingereicht wird.

### Ablauf

```text
1. Trigger: Wenn ein Element erstellt wird
            (SiteInspections)
        ↓
2. Anhänge abrufen
        ↓
3. Für jeden Anhang
   → Zeile in Excel-Tabelle hinzufügen
        ↓
✅ Excel wird automatisch aktualisiert
```

### Feldzuordnung

| Excel-Spalte        | SharePoint-Quelle                  |
| ------------------- | ---------------------------------- |
| ProjectName         | Trigger: ProjectName               |
| InspectionDate      | Trigger: InspectionDate            |
| Inspector           | Trigger: Inspector                 |
| ConstructionElement | Trigger: ConstructionElement Value |
| DefectPresent       | Trigger: DefectPresent             |
| Comment             | Trigger: Comment                   |
| InspectionPhotoURL  | Anhänge abrufen: AbsoluteUri       |

<img width="952" height="733" alt="image" src="https://github.com/user-attachments/assets/b3a0d075-9a74-4165-8417-e838a44b2a66" />



---

## 📊 Excel – Berichterstellung

Alle Inspektionen werden automatisch in einer strukturierten Excel-Tabelle protokolliert.

**Datei:** `InspectionReport.xlsx`

**Tabelle:** `InspectionTable`

**Speicherort:** OneDrive for Business

### Anzeigen der Fotos

Jede Zeile enthält die Spalte **InspectionPhotoURL**, die einen direkten Link zum in SharePoint gespeicherten Foto enthält. Durch Anklicken des Links wird das Foto im Browser geöffnet.

<img width="1530" height="318" alt="image" src="https://github.com/user-attachments/assets/0ea71d4d-fc8e-430b-8dd8-d0f654ee6732" />


---

## 🚀 Verwendung

1. Öffnen Sie die **Construction Inspection App** auf Ihrem mobilen Gerät.
2. Füllen Sie alle Inspektionsfelder aus.
3. Fotografieren Sie den festgestellten Mangel mit der Kamera.
4. Tippen Sie auf **„Inspektion senden“**.
5. Die Daten werden automatisch in SharePoint gespeichert.
6. Power Automate überträgt die Informationen innerhalb weniger Sekunden nach Excel.

---

## 🔮 Zukünftige Erweiterungen

* [ ] Automatische PDF-Berichte für jede Inspektion erstellen
* [ ] E-Mail-Benachrichtigung bei neuen Mängelmeldungen
* [ ] Galerie zur Anzeige aller bisherigen Inspektionen
* [ ] Integration von Azure Blob Storage für große Mengen an Fotos
* [ ] Power-BI-Dashboard zur Analyse und Auswertung von Mängeln

---
