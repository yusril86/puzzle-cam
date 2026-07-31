# PuzzleCam — Gesture Capture

App de fotomatón controlada por gestos manuales que corre completamente en el navegador. Sin instalación, sin backend, sin dependencias que instalar.

---

# PuzzleCam — Gesture Capture

Photobooth app controlled by hand gestures that runs entirely in the browser. No installation, no backend, no extra dependencies.

---

## **DESCRIPTION**

PuzzleCam captures a photo framed by your hands, converts it into a 3x3 puzzle with a black-and-white photobooth effect, and lets you assemble it using pinch gestures. When completed, it saves the result into a downloadable photo strip.

---

## **SYSTEM REQUIREMENTS**

- **Browser:** Chrome or Edge (recommended), Firefox
- **Hardware:** Webcam
- **Internet connection:** Required to download the MediaPipe model (~10MB, only the first time)
- **Local server:** The app must be served over HTTP(S) (cannot be opened directly as a file)

---

## **INSTALL & RUN**

1. Clone the repository

```bash
git clone https://github.com/mishu006/Puzzle.git
cd Puzzle
```

2. Run a local static server

The app uses ES modules and camera access, so it needs to be served over HTTP.

Install the Live Server extension in VS Code and click **Go Live**, or run a simple static server such as:

```bash
python3 -m http.server 5500
```

3. Open in your browser

```
http://localhost:5500
```

Allow camera access when prompted.

---

## **PROJECT STRUCTURE**

```
Puzzle/
├── index.html        # App entry
├── app.js            # Main logic (tracking, puzzle, gallery)
├── css/
│   └── styles.css    # Styles and layout
└── .gitignore
```

PuzzleCam captures a photo framed by your hands, converts it into a 3x3 puzzle with a black-and-white photobooth effect, and lets you assemble it using pinch gestures. When completed, it saves the result into a downloadable photo strip.

---

## **SYSTEM REQUIREMENTS**

- **Browser:** Chrome or Edge (recommended), Firefox
- **Hardware:** Webcam
- **Internet connection:** Required to download the MediaPipe model (~10MB, only the first time)
- **Local server:** The app must be served over HTTP(S) (cannot be opened directly as a file)

---

## **INSTALL & RUN**

1. Clone the repository

```bash
git clone https://github.com/mishu006/Puzzle.git
cd Puzzle
```

2. Run a local static server

The app uses ES modules and camera access, so it needs to be served over HTTP.

Install the Live Server extension in VS Code and click **Go Live**, or run a simple static server such as:

```bash
python3 -m http.server 5500
```

3. Open in your browser

```
http://localhost:5500
```

Allow camera access when prompted.

---

## **PROJECT STRUCTURE**

```
Puzzle/
├── index.html        # App entry
├── app.js            # Main logic (tracking, puzzle, gallery)
├── css/
│   └── styles.css    # Styles and layout
└── .gitignore
```

 # PuzzleCam — Gesture Capture

Photobooth app controlled by hand gestures that runs entirely in the browser. No installation, no backend, no extra dependencies.

---

## DESCRIPTION

PuzzleCam captures a photo framed by your hands, converts it into a 3x3 puzzle with a black-and-white photobooth effect, and lets you assemble it using pinch gestures. When completed, it saves the result into a downloadable photo strip.

---

## SYSTEM REQUIREMENTS

- **Browser:** Chrome or Edge (recommended), Firefox
- **Hardware:** Webcam
- **Internet connection:** Required to download the MediaPipe model (~10MB, only the first time)
- **Local server:** The app must be served over HTTP(S) (cannot be opened directly as a file)

---

## INSTALL & RUN

1. Clone the repository

```bash
git clone https://github.com/mishu006/Puzzle.git
cd Puzzle
```

2. Run a local static server

The app uses ES modules and camera access, so it needs to be served over HTTP.

Install the Live Server extension in VS Code and click **Go Live**, or run a simple static server such as:

```bash
python3 -m http.server 5500
```

3. Open in your browser

```
http://localhost:5500
```

Allow camera access when prompted.

---

## PROJECT STRUCTURE

```
Puzzle/
├── index.html        # App entry
├── app.js            # Main logic (tracking, puzzle, gallery)
├── css/
│   └── styles.css    # Styles and layout
└── .gitignore
```

---

## CONTROL GESTURES

| Gesture | Action |
|---|---|
| Both hands pinching | Freeze capture area and start countdown |
| Pinch on a piece (one hand) | Drag a puzzle piece |
| Closed fist (hold) | Save completed puzzle / Reset board |

---

## APP FLOW

1. Show both hands to the camera and pinch to define the capture frame
2. Hold the pinch during the countdown — the photo is taken automatically
3. The photo is split into a 3x3 puzzle with a photobooth B&W filter
4. Rearrange pieces using pinch gestures
5. When complete, close your fist to save to the strip with a shatter animation
6. Download the full strip once you have 3 saved puzzles

---

## TECH STACK

- **[MediaPipe Tasks Vision](https://developers.google.com/mediapipe)** `v0.10.14` — hand landmark detection
- **Canvas 2D API** — rendering, puzzle pieces, photobooth effect
- **JavaScript (ES Modules)** — no frameworks
- **CSS Custom Properties** — theming and layout

All external dependencies are loaded from CDN. No build or installation required.

---

## TROUBLESHOOTING

### Camera won't turn on

Ensure no other app (Teams, Zoom, Discord, etc.) is using the camera in the background.

### Model fails to load

Check your internet connection. The MediaPipe model (~10MB) is downloaded from `storage.googleapis.com` and the runtime from `cdn.jsdelivr.net`. If those domains are blocked, the app won't start.

### Black screen

Make sure you're serving the app from a local server (HTTP), not opening the file directly.

### Pinch gesture not detected

Ensure good lighting and that both hands are visible to the camera. Bring thumb and index closer until the yellow point on screen activates.

---

## BROWSER COMPATIBILITY

| Browser | Support |
|---|---|
| Chrome / Edge | Recommended |
| Firefox | Supported |
| Safari | Limited (may require additional permissions) |
| Mobile | Limited (desktop recommended) |

---

## LICENSE

MIT — free to use, modify and share.
