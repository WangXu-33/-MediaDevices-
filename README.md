# Gesture Color Video Studio

A browser-based creative drawing tool that uses the webcam, MediaPipe hand landmarks, and Vue Canvas layers to draw colorful strokes with hand gestures.

## Features

- Live webcam preview.
- Hand landmark detection powered by MediaPipe Tasks Vision.
- Color, rainbow, neon, and eraser brush modes.
- Pinch-to-write mode for better stroke control.
- Desktop writing enhancement for laptop webcam angles.
- Adjustable safe-area mapping for easier edge drawing.
- Two-hand framing gesture with manual or automatic screenshot capture.
- PNG image export and WebM recording.

## Tech Stack

- Vue 3
- Vite 4
- MediaPipe Tasks Vision
- Canvas API
- MediaRecorder API
- lucide-vue-next

## Local Development

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```
