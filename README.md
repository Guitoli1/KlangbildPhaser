# Klangbild Phaser

Klassischer Pedal-Phaser mit 4, 6, 8 oder 12 Stufen – vom schmatzenden 70er-Funk-Phaser bis zum
tiefen Jet-Sweep. Audio Unit für Logic Pro (außerdem VST3 und Standalone), gebaut mit [JUCE](https://juce.com).
Gehört vor oder hinter das Amp-Profil (NAM) – auch im **Klangbild Kanalzug** als Pedal-Steckplatz.

![Klangbild Phaser](docs/screenshot.png)

## Bedienung

| Regler | Wirkung |
|---|---|
| **Geschwindigkeit** | 0,05 – 10 Hz, oder im Songtempo (TEMPO: IM TAKT + Notenwert von 2 Takten bis 1/16) |
| **Tiefe** | wie weit die Kerben wandern |
| **Stufen** | 4 (klassisch, dezent) · 6 · 8 · 12 (tief, Jet-artig) – je mehr Stufen, desto mehr Kerben |
| **Mitte** | Mittellage des Sweeps: tief ↔ hoch |
| **Resonanz** | ±90 % Rückkopplung – macht die Kerben schärfer und singender |
| **Mix** | trocken ↔ nass; bei 50 % sind die Kerben am tiefsten (klassischer Pedal-Klang) |
| **Stereo-Bild** | rechter Kanal mit um 90° versetztem LFO |
| **Charakter** | *Vintage*: leichte Transistor-Sättigung und weiche Höhen wie ein altes Pedal · *Modern*: sauber, volle Bandbreite |
| **Ausgang** | ±12 dB |

Die Anzeige zeigt den Frequenzgang mit den wandernden Kerben und die aktuelle Mittenfrequenz.

### Presets
Standard · Script – 70er Funk · Block – mit Resonanz · Rhythmus – im Takt (1/4) · Clean – langsam & breit ·
Rhodes – Stereo-Phaser · Tief – 8 Stufen singend · Jet – 12 Stufen · Wobble – schnell · Bass-Phaser

Alle Presets sind auf etwa gleiche Lautheit eingepegelt (±0,5 dB). Keine Latenz.

## Installation in Logic Pro

Am einfachsten über den [Klangbild-Installer](https://github.com/Guitoli1/KlangbildInstaller):

```bash
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Selbst bauen

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```
