# Monopoly Projekt Wiki

## Inhaltsverzeichnis
1. [Projektübersicht](#projektübersicht)
2. [Architektur](#architektur)
3. [Spielablauf](#spielablauf)
4. [Projektstruktur](#projektstruktur)
5. [Setup und Installation](#setup-und-installation)
6. [Contribution Guidelines](#contribution-guidelines)

## Projektübersicht
Ein Monopoly-Spiel implementiert in Scala, basierend auf dem klassischen Brettspiel. Das Projekt verwendet das MVC-Pattern und ein State-Pattern für die Spielzustandsverwaltung.

### Hauptfunktionen
- Digitale Version des klassischen Monopoly-Spiels
- Mehrspielermodus
- Textbasierte Benutzeroberfläche (TUI)
- Zustandsbasierte Spielsteuerung
- Grundstücksverwaltung und Handelssystem

## Architektur

### Model-View-Controller (MVC)
- **Model**: Spiellogik und Datenverwaltung
- **View**: Textbasierte Benutzeroberfläche (TUI)
- **Controller**: Spielablaufsteuerung und Event-Handling

### Hauptkomponenten
```scala
de.htwg/
├── controller/
│   └── Controller.scala       // Spielsteuerung und Event-Handling
├── model/
│   ├── Field.scala           // Spielfeld-Implementierungen
│   ├── Player.scala          // Spieler-Logik
│   └── Game.scala           // Hauptspiellogik
└── view/
    └── Tui.scala            // Textbasierte Benutzeroberfläche
```

## Spielablauf

### Grundlegende Spielregeln
1. **Spielstart**
   - Spieler wählen ihre Spielfiguren
   - Startgeld wird verteilt
   - Spielreihenfolge wird festgelegt

2. **Spielzug**
   - Würfeln
   - Figur bewegen
   - Aktionen ausführen (kaufen, Miete zahlen, etc.)
   - Zusätzliche Aktionen (Häuser bauen, handeln)

3. **Spielende**
   - Ein Spieler ist bankrott
   - Spieler mit höchstem Vermögen gewinnt

### Spielmechaniken
- Würfelsystem
- Grundstücksverwaltung
- Miet- und Kaufsystem
- Gefängnissystem
- Ereignis- und Gemeinschaftskarten

## Projektstruktur

### Spielfeld
- **Feldtypen**
  - Straßen (kaufbar, bebaubar)
  - Bahnhöfe
  - Versorgungswerke
  - Ereignisfelder
  - Gemeinschaftsfelder
  - Spezialfelder (Start, Gefängnis, etc.)

### Spieler
- **Attribute**
  - Name
  - Kontostand
  - Position
  - Besitztümer
  - Gefängnisstatus

- **Aktionen**
  - Würfeln
  - Kaufen/Verkaufen
  - Miete zahlen/kassieren
  - Häuser bauen
  - Handeln

## Setup und Installation

### Voraussetzungen
- Scala 3.3
- sbt (Scala Build Tool)
- Java SDK 23

### Build und Start
```bash
# Projekt klonen
git clone [repository-url]

# In Projektverzeichnis wechseln
cd monopoly

# Abhängigkeiten laden und Projekt bauen
sbt compile

# Tests ausführen
sbt test

# Spiel starten
sbt run
```

## Contribution Guidelines

### Git Workflow
1. Feature-Branch erstellen
```bash
git checkout -b feature/neue-funktion
```

2. Änderungen committen
```bash
git add .
git commit -m "Beschreibung der Änderungen"
```

3. Pull Request erstellen
- Branch pushen
- PR auf GitHub erstellen
- Review anfordern

### Coding Standards
- Scala Code Style Guide befolgen
- Dokumentation für neue Funktionen
- Tests für neue Features
- Meaningful commit messages

### Testing
```bash
# Alle Tests ausführen
sbt test

# Spezifische Test-Suite ausführen
sbt "testOnly de.htwg.model.PlayerTest"
```

### Documentation
- Scaladoc für Klassen und Methoden
- README.md aktuell halten
- Wiki-Dokumentation pflegen

### Best Practices
1. **Commit Messages**
   ```
   feat: Neue Funktion XY hinzugefügt
   fix: Problem mit Spielerzug behoben
   docs: Wiki-Dokumentation aktualisiert
   ```

2. **Branch Naming**
   ```
   feature/beschreibung
   bugfix/beschreibung
   docs/beschreibung
   ```

3. **Code Reviews**
   - Mindestens ein Review vor Merge
   - Automatische Tests müssen bestanden sein
   - Dokumentation muss aktuell sein
```