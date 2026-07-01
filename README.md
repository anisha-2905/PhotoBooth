# Puzzle Booth

An interactive AI-powered photo booth that transforms a captured photo into a draggable puzzle using real-time hand tracking.

Users create a frame with both hands, capture a photo using pinch gestures, solve the generated puzzle using hand gestures, and save the completed image as part of a downloadable photo strip.

---

## Features

- Real-time webcam capture
- Real-time hand tracking using MediaPipe
- Touch-free interaction through computer vision
- Gesture-based controls (pinch & fist)
- Automatic photo-to-puzzle generation
- Vintage photobooth image effects
- Downloadable photo strip
- Session recording download
- Puzzle shatter animation
- Interactive desktop-style UI

---

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6)
- MediaPipe Tasks Vision
- Hand Landmarker
- Computer Vision
- Machine Learning (Hand Gesture Recognition)

---

## How It Works

### 1. Position Your Hands

Create a frame using both hands.

### 2. Capture

Pinch with both hands and hold briefly.

A countdown begins before capturing the image.

### 3. Solve the Puzzle

The captured image is divided into puzzle pieces.

Use a pinch gesture to drag pieces into their correct positions.

### 4. Save

After completing the puzzle, make a fist.

The completed image is automatically saved to the photo strip.

### 5. Download

You can download:

- Photo Strip (.png)
- Recorded Session (.webm)

---

## Controls

| Gesture | Action |
|----------|--------|
| Pinch | Capture / Drag puzzle pieces |
| Fist | Save completed puzzle or reset |

---

## Project Structure

```
Puzzle-Booth/
│
├── css/
│   └── styles.css
│
├── assets/
│
├── app.js
├── index.html
└── README.md
```

---

## Getting Started

Clone the repository

```bash
git clone https://github.com/yourusername/puzzle-booth.git
```

Open the project

```bash
index.html
```

Or use a local server.

Example:

```bash
npx serve
```

---

## Screenshots

### Desktop

(Add screenshot here)

### Puzzle Mode

(Add screenshot here)

### Photo Strip

(Add screenshot here)

---

##  Highlights

- Real-time computer vision interaction
- Touch-free gesture controls
- Interactive puzzle gameplay
- Canvas-based rendering
- Dynamic animations
- Modern browser APIs

---

## Future Improvements

- Multiple puzzle difficulty levels
- Custom photo filters
- Multiplayer mode
- Sound settings
- Mobile optimization
- More photo booth themes

---

## Author

**Anisha Salaskar**
