# Floor plan to house: scroll-driven architecture walkthrough

A blueprint floor plan whose walls grow out of the drawing as you scroll; the camera then walks through seven rooms of a fictional courtyard house and rises to a bird's-eye view at the end. Floor plan and 3D model are built from the same data, and every material is a procedural shader.

**[Live demo](https://seofessionals-3js.github.io/Bauplanvisualisierung/)**

![Bird's-eye view of the finished courtyard house, cut open to show its furnished rooms, with trees and long shadows on a lawn](docs/preview.jpg)

**Tech:** three.js r160 (0.160.1) from jsDelivr, vanilla JavaScript in plain script files, no build step, custom GLSL shaders (ShaderMaterial and onBeforeCompile), WebGL 2

**Highlights**
- Floor plan and 3D house come from the same numbers in `js/house.js`, so what is in the plan is in the model.
- No image files: brick, plaster, oak, travertine, zinc, sky and terrain are generated in shaders.
- Custom scroll sequence with a camera path over keyframes; each room stays a line drawing until the camera arrives, then the materials wipe in.
- Honours `prefers-reduced-motion` (no smooth scrolling, shorter intro, no UI transitions).

Built with AI-assisted coding (Claude Code). The detailed notes below are in German.

---

## Ausführliche Beschreibung (Deutsch)

Ein Grundriss, der beim Scrollen zum Haus wird. Die Seite zeigt „Haus Eiche“, ein eingeschossiges Hofhaus mit 355 m², als Rundgang für ein Architekturbüro.

## Was die Seite macht

- Sie startet als Blaupause: Grundriss Erdgeschoss mit Achsen, Maßketten und Raumnamen.
- Beim Scrollen wachsen die Wände aus dem Plan, die Kamera kommt zur Haustür herunter und geht durch sieben Stationen: Eingang, Wohnen, Kochen und Essen, Hof, Galerie, Schlafen, Terrasse.
- Jeder Raum bleibt Strichzeichnung, bis die Kamera ankommt. Dann wischen die Materialien darüber.
- Zu jedem Raum gibt es einen Marker mit aufklappbarer Akte.
- Am Ende steigt die Kamera in die Vogelperspektive, die Wände sinken zurück, und die Planrolle fährt wieder über das Haus.

Grundriss und Haus stammen aus denselben Zahlen (`js/house.js`). Was im Plan steht, steht auch im Modell.

## Technik

- three.js r160 von jsDelivr, sonst keine Bibliothek
- kein Build-Schritt, einfache Dateien
- keine Bilddateien: Backstein, Putz, Eiche, Travertin, Zink, Himmel und Gelände entstehen im Shader
- eigener Scroll-Ablauf mit Kamerafahrt über Stützpunkte

| Datei | Inhalt |
| --- | --- |
| `index.html` | Seite, Texte, Styles |
| `js/engine.js` | Renderer, Shader für Blaupause und Materialien, Geometrie-Sammler |
| `js/house.js` | Wände, Fenster, Böden, Dach, Haustür |
| `js/site.js` | Gelände, Hof, Terrasse, Bäume, Himmel, Licht, Feuer |
| `js/staging.js` | Möbel je Raum |
| `js/story.js` | Planblatt, Kamera, Ablauf, Oberfläche |

## Lokal ansehen

Die Seite braucht einen kleinen Webserver, zum Beispiel:

```
python -m http.server 8000
```

Danach `http://localhost:8000` öffnen. Mit `#direkt` am Ende der Adresse wird das Intro übersprungen.

## Hinweise

- Konzeptstudie. Das Büro „Nordlot Architekten“, das Haus und die Adresse sind erfunden.
- Die Idee „Grundriss wird beim Scrollen zum Haus“ folgt dem Vorbild [Casa Serra](https://github.com/sam1983aing/casa-serra) von Sam Aing. Code, Haus, Texte und Gestaltung sind neu.
- Am besten auf dem Laptop. Die Seite braucht WebGL 2.
