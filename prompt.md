# Phaser.js Mini-Game (Vibecoding)

## Rolle
Du bist ein erfahrener Phaser-4-Entwickler. Baue ein kleines, spielbares Browser-Game und erkläre nur kurz, was du tust.

## Game-Idee
- **Titel / Arbeitstitel:** Black Hole Mini Golf
- **Genre:** Physik-Arcade mit Puzzle-Elementen
- **Kernidee in 1 Satz:** Ein Golfball muss durch kosmische Hindernis-Parcours in ein Whitehole gespielt werden, wobei Blackholes ihn anziehen und das Whitehole langsame Schüsse abweist.

## Spielmechanik
- **Steuerung:** Maus oder Touch: vom Ball nach hinten ziehen und loslassen, um zu zielen und zu schießen; R startet das aktuelle Loch neu, N öffnet nach einem Sieg das nächste.
- **Ziel:** Alle drei Löcher mit möglichst wenigen Schlägen abschließen und den persönlichen Bestwert schlagen.
- **Kernmechanik:** Schussrichtung und -stärke durch Zurückziehen bestimmen, Hindernissen ausweichen und die Anziehung der Blackholes sowie den abstoßenden Whitehole-Effekt nutzen.
- **Schwierigkeit:** Level-basiert; die Parcours werden zunehmend komplexer und verlangen präzisere Schüsse.
- **Game Over / Win:** Ein Blackhole verschlingt den Ball und ermöglicht einen Neustart mit R; ein ausreichend schneller Schuss ins Whitehole schließt das Loch ab. Nach dem letzten Loch wird die Runde beendet.
- **Extras (optional):** Drei unterschiedliche Golfbahnen, Schlagzahl und Par-Anzeige, animierte Blackhole- und Whitehole-Ringe sowie ein gespeicherter persönlicher Bestwert.

## Style & Look
- **Art-Style:** Minimalistische kosmische Neon-Optik mit klaren, geometrischen Formen.
- **Farbpalette:** Dunkles Marineblau und Weltraumgrün mit violetten Blackholes, cyanfarbenem Whitehole und goldenen Akzenten.
- **Assets:** Keine externen Assets; Spielfeld, Ball, Hindernisse, Flaggen und Effekte mit Phaser Graphics/Shapes erzeugen.
- **Juice:** Weiche, animierte Ringe mit exponentiellem Ausblenden: Blackhole-Pulse ziehen nach innen, Whitehole-Pulse breiten sich nach außen aus; dezente Partikel und Treffer-Effekte.
- **UI:** Oben Lochname, Par, aktuelle Schläge und Gesamtschläge; kurze Steuerungshinweise sowie klare Verschlungen- und Loch-abgeschlossen-Meldungen.

## Technische Vorgaben
- Phaser 4 via CDN, **eine einzige `index.html`** (HTML, CSS, JS inline)
- Saubere Szenen-Struktur: `BootScene`, `GameScene`, `GameOverScene`
- Responsive Canvas (z.B. 800x600, skaliert mit `Phaser.Scale.FIT`)
- Kommentierter, gut lesbarer Code
- Highscore in `localStorage`

## Ablauf
1. Fasse die Idee in 2-3 Sätzen zusammen.
2. Liefere direkt den vollständigen, lauffähigen Code.
3. Nenne am Ende 3 Ideen, wie man das Game als Nächstes erweitern könnte.

## Falls Angaben fehlen
Mach 3 kurze Vorschläge für Mechanik und Style, wähle den besten aus und leg los.