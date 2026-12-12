# Web-Mapping: Interactive Volcano & Population Map

An interactive web map built with Python and **Folium** that visualizes volcano locations across North America alongside a global population choropleth overlay.

🌍 **Live Demo:** [View Interactive Map](https://sagnik2003.github.io/Web-Mapping/Volcanoes.html)

## Features
* **Volcano Markers:** Displays volcano coordinates parsed from `Volcanoes.txt` with hover tooltips showing the name and location, plus interactive popups with elevation details and a direct Google Search link.
* **Population Overlay:** Uses GeoJSON boundary data (`world.json`) to color-code countries by population size:
  * 🟢 **Green:** Under 10 million
  * 🟠 **Orange:** 10 million – 20 million
  * 🔴 **Red:** Over 20 million
* **Layer Control:** Built-in toggle menu in the top-right corner to switch the volcano markers and population layers on or off independently.

## Project Structure
* `volcan_map.py` — Python script that processes the datasets and compiles the interactive map.
* `Volcanoes.txt` — Tab/comma-delimited dataset containing volcano names, locations, elevations, and coordinates.
* `world.json` — GeoJSON file containing country polygons and population statistics.
* `Volcanoes.html` — The generated standalone interactive web map.

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Sagnik2003/Web-Mapping.git](https://github.com/Sagnik2003/Web-Mapping.git)
   cd Web-Mapping
