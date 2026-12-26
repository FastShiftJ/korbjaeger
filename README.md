# Korbjäger

Ein 3D-Basketballspiel für den Browser von Fast-Shift_J Studios.

![Der Dachplatz bei Nacht: brennender Ball vor Korb und Stahlträger](vorschau.png)

## Spielen

`index.html` herunterladen und im Browser öffnen. Alles steckt in dieser einen Datei, sie läuft auch offline. Der Browser braucht WebGL.

- **Werfen:** Ball mit Maus oder Finger zurückziehen und loslassen. Nach unten ziehen gibt Kraft, seitlich ziehen gibt die Richtung.
- **Tastatur:** Pfeiltasten zielen, Leertaste wirft, P pausiert, M schaltet den Ton.

## Regeln

- **Endlos:** 3 Leben, jeder Fehlwurf kostet eins.
- **Auf Zeit:** 60 Sekunden, die Uhr startet mit dem ersten Wurf.
- Ein Treffer gibt 1 Punkt, ohne Ringberührung 2 Punkte.
- Drei saubere Treffer in Folge setzen den Ball in Flammen. Dann gibt jeder Treffer 1 Punkt extra, bis du den Ring berührst oder danebenwirfst.
- Mit der Zeit bewegt sich der Korb, dann kommen Wind und Hindernisse dazu.
- Sechs weitere Bälle lassen sich freispielen.

Highscores und Bälle speichert das Spiel nur im jeweiligen Browser.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | Das Spiel in 3D |
| `korbjaeger-2d.html` | Die frühere 2D-Fassung |
| `lizenzen/` | Lizenzen von three.js und den Schriften Bungee und Figtree |
