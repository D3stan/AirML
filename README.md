# AirML

Predicting the nightly price and the occupancy of Airbnb listings in Italian cities, plus a small web app to play with the models.

![AirML demo](docs/demo.gif)

**Live demo:** https://airml.0xpuddu.com/dashboard

## What's in here

- `main.ipynb`: the main part of the project, where most of the work lives.
- `calendar_feature_engineering.ipynb`: the steps we used to extract data from `calendars.csv`.
- `web-app/`: FastAPI backend serving the exported models + a React/Vite/Tailwind dashboard. Pick a city, describe the place, get a price and a month-by-month occupancy estimate. Running it without Docker is explained in [web-app/README.md](web-app/README.md).

## Run it

Web app, the quick way (from the repo root):

```bash
docker network create dokploy-network  # once, the compose file expects it (it's what our server uses)
docker compose up --build
```

Frontend on http://localhost:5173, API on http://localhost:8000/docs.

Notebooks (dev setup):

1. Install Miniconda (`winget install Anaconda.Miniconda3` on Windows).
2. Clone the repo and open an Anaconda prompt in it.
3. `conda env create -f environment.yml`, then `conda activate adi`.
4. `nbstripout --install` and `nbdime config-git --enable`, so git plays nice with notebooks.
5. Open `main.ipynb` in Jupyter or VS Code and run the cells in order.

Notebook merge conflicts: run `nbdime mergetool` ([docs](https://nbdime.readthedocs.io/en/latest/)).

## Who

Project for *Programmazione di applicazioni Data Intensive*, University of Bologna, A.Y. 2025-2026.

Made by Matteo Ceccarelli, Alessandro Porcheddu, Nicolas Tazzieri, Matteo Todeschi

{`matteo.ceccarelli12`, `alessandro.porcheddu`, `nicolas.tazzieri`, `matteo.todeschi2`}@studio.unibo.it
