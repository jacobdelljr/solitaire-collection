# Solitaire Collection

Solitaire Collection is a JavaFX desktop application for Klondike and Spider Solitaire.

This project was developed as coursework for CSC 360: Software Development with AI at Eastern Connecticut State University.

## Game Modes

### Klondike Solitaire

- Turn 1 or Turn 3 card draw
- Standard seven-column tableau and four foundations
- Tableau builds down in alternating colors; only Kings can fill empty columns
- Foundations build up by suit from Ace to King; complete all four to win
- Only the top waste card is playable
- Unlimited stock recycling

### Spider Solitaire

- One-suit, two-suit, or four-suit games
- Standard ten-column tableau
- Tableau builds down regardless of suit; any card or valid sequence can fill an empty column
- Same-suit descending sequences can be moved together
- Completed same-suit King-to-Ace sequences are removed from play; complete eight to win
- Stock deals one card to each column when all columns are nonempty

## Implemented Features

- Custom typographic playing-card faces and backs with a royal navy interface
- JavaFX mode-selection menu and interactive game boards
- Drag-and-drop and click-to-move card interactions
- Shuffled new games and game-specific move validation
- Klondike stock draws and unlimited recycling
- Spider stock row deals and automatic completed-run removal
- Automatic exposure of newly uncovered tableau cards
- Undo for moves and stock actions, including automatic flips and run removals
- Animated initial deals, Klondike Turn 3 draws, and Spider stock deals
- Win detection and a game-completion message
- Confirmation before returning to the menu or closing an active game

## Design

The game logic is separate from the JavaFX presentation layer and is tested independently with JUnit 5. Both game modes share core classes for cards and piles, while Klondike and Spider implement their own rules.

## Project Structure

```text
.github/workflows/                         # GitHub Actions build and reports
solitaire-app/
├── src/main/java/com/jd/solitaireapp/      # Game model and entry points
│   └── ui/                               # JavaFX views and interactions
├── src/main/resources/                   # Card artwork and stylesheets
├── src/test/java/                        # Game model tests
├── pom.xml                               # Build, coverage, and documentation
├── mvnw
└── mvnw.cmd                              # Maven Wrapper
```

## Technology

- Java 23
- JavaFX 21
- Apache Maven
- JUnit 5
- JaCoCo coverage reports and verification
- PlantUML class diagram generation
- Git and GitHub Actions

## Development

With JDK 23 installed and `JAVA_HOME` set, change into `solitaire-app` from the repository root. Run the Maven Wrapper commands from that directory in PowerShell:

```powershell
cd solitaire-app
.\mvnw.cmd javafx:run          # Launch the JavaFX application
.\mvnw.cmd clean verify        # Run tests and enforce coverage thresholds
.\mvnw.cmd clean verify site   # Also generate JavaDoc and JaCoCo reports
.\mvnw.cmd clean process-classes # Generate the PlantUML class diagram
```

On macOS/Linux, replace `.\mvnw.cmd` with `sh ./mvnw`. Each `clean` command removes previous build output; run the commands individually as needed.

Generated output paths, relative to `solitaire-app`:

- JavaDoc: `target/site/reports/apidocs/index.html`
- JaCoCo: `target/site/jacoco/index.html`
- PlantUML: `target/generated-docs/classes.puml`

The class diagram is generated from `com.jd.solitaireapp`, including JavaFX components, during Maven's `process-classes` phase. Coverage verification requires 80% instruction and 70% branch coverage for application logic, excluding the JavaFX UI and application entry point. Reports include those presentation classes.

GitHub Actions runs `clean verify site` on each push. Generated build artifacts under `target/` are excluded from Git.
