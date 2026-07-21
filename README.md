# Warehouse Management with JavaScript

Interactive **3D warehouse management** web app built with **vanilla JavaScript** and **Three.js**.

Define warehouse dimensions and shelf count, visualise the structure in a real-time orbit-controllable 3D scene, then register products per shelf with automatic weight / volume summaries.

Originally developed for the **Bright Expo 2024 – AI & Innovation Challenge** (Strasbourg, France).

**Team Lead:** Amir Arsalan Tayebi

---

## Official repository

| Field | Value |
| ----- | ----- |
| **Repository name** | `warehouse-management-javascript` |
| **Suggested GitHub description** | Smart 3D warehouse management system with Three.js visualisation, shelf configuration and product arrangement (vanilla JavaScript). |
| **Visibility** | Public |
| **Author** | Amir Arsalan Tayebi (Team Lead) |

## Features

- Parametric warehouse builder (length, width, height, shelves)
- Real-time 3D visualisation (walls, floor, ceiling, shelves, lighting)
- OrbitControls camera (rotate / zoom / pan)
- Dynamic per-shelf product forms (name, weight, volume)
- Summary dialog with totals via SweetAlert2
- Input validation

## Requirements

Internet access on first load (CDN: Three.js, Bootstrap 5, SweetAlert2).

## Project structure

```
warehouse-management-javascript/
├── index.html      # Full UI + Three.js scene + management logic
├── LICENSE
├── .gitignore
└── README.md
```

## Getting started

```bash
python -m http.server 8000
# open http://localhost:8000/
```

1. Enter warehouse dimensions and shelf count → **Create Smart Warehouse**
2. Orbit / zoom the 3D scene
3. Fill product details → **Process and Arrange Products**

## Tech stack

- Three.js r128 (+ OrbitControls)
- Bootstrap 5
- SweetAlert2
- Vanilla JavaScript (ES6 classes)

## Author

**Amir Arsalan Tayebi** — Team Lead  
Gold Medal, Bright Expo 2024 AI Challenge (Strasbourg, France)

## License

Released under the [MIT License](LICENSE).
