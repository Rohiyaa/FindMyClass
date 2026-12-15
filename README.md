# Find My Class

Find My Class is a location finder for the Graphic Era Hill University, Bhimtal campus. It helps students quickly search for a classroom or facility and shows its building, floor, building image, and map location.

## Features

- Search campus classrooms and facilities by name
- View the matching building and floor
- See a photograph of the building
- Open the building location on Google Maps
- Switch between light and dark themes

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Google Maps JavaScript API
- CSV data files

## Getting Started

The project does not require a build step or package installation.

```bash
git clone https://github.com/RohitSingh-04/FindMyClass.git
cd FindMyClass
python3 -m http.server 5501
```

Open `http://localhost:5501` in your browser.

## Data

The search data is stored in:

- `data/classes.csv` — classroom and facility names, floors, and buildings
- `data/blocks.csv` — building names and map coordinates

Add or update campus locations in these CSV files to keep search results current.

## Project Team

- **Rohit Singh** — Project Manager and Database Developer
- **Rahul** — UI/UX Designer
- **Deepak** — Data Mining
- **Shubham** — Frontend Developer
