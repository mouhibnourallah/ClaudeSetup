# Hello World App

## Overview
A simple "Hello, World!" page converted from plain HTML to a React + Vite app.

## Stack
- **Framework:** React 19
- **Build tool:** Vite 8
- **Port:** 5173

## Structure
```
src/
  App.jsx       # Main component — renders the Hello World heading
  App.css       # All styles (dark background, glowing gold text, Special Elite font)
  main.jsx      # React entry point
```

## Styles
- Background: dark brown (`#1a1209`) with a subtle scanline gradient
- Text: gold (`#e8c97a`) with glow effect and drop shadow
- Font: Special Elite (Google Fonts), fallback to Courier New
- Border: double-border effect using `::before` pseudo-element

## Running Locally
```bash
npm run dev
```
Open http://localhost:5173
