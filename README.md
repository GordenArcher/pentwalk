# PentWalk

PentWalk is an interactive campus exploration platform designed for Pentecost University. It combines a custom-built campus map with immersive 360° virtual tours, allowing users to navigate and experience the campus in a simple and intuitive way.

---

## Features

* Custom interactive campus map (SVG-based)
* Clickable buildings with detailed information
* Search locations across campus
* Direction-based navigation between key points
* 360° virtual tour (walkthrough experience)
* Mobile-friendly and embeddable on websites

---

## How It Works

PentWalk is built around a simple but powerful concept:

* The campus map is rendered as a custom SVG
* Each building or location is mapped to structured data
* 360° panorama scenes represent real-world locations
* Hotspots connect scenes to simulate movement (like walking)

---

## Virtual Tour System

Each location in the tour is defined as a "scene":

```js
{
  main_gate: {
    title: "Main Gate",
    image: "/tours/main-gate.jpg",
    hotspots: [
      { label: "Go to Admin Block", target: "admin_block" }
    ]
  }
}
```

Scenes are connected to create a seamless walkthrough experience across campus.

---

## Project Structure

```
frontend/
  components/
    CampusMap.tsx
    VirtualTour.tsx
  data/
    places.json
    tourScenes.js

assets/
  tours/
    main-gate.jpg
    admin-block.jpg
    library.jpg
```

---

## Goal

To create a simple, accessible, and immersive way for students, visitors, and staff to explore Pentecost University without needing a physical tour.

---

## Future Improvements

* Admin dashboard to manage locations and tours
* Advanced routing system between buildings
* 360° indoor views
* Analytics for user interactions
* Mobile app version (React Native)

---

## Status

In development — MVP focuses on map + basic virtual tour.

---

## Contribution

This project is currently in early development. Contributions, suggestions, and ideas are welcome.

---

## License

MIT License
