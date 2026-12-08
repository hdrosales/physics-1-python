# Physics I in Python

Short Jupyter notebooks for a first university course in **classical mechanics and thermodynamics**.
Each one takes a classic problem, solves it numerically in a few lines of Python and compares the result
with the theory you see in class. Open them in Google Colab — nothing to install.

| Notebook | Topic | Open |
|---|---|---|
| [01 · Projectile with air drag](notebooks/01_projectile_drag.ipynb) | Newton's 2nd law, ODEs, why 45° is not the best angle | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hdrosales/physics-1-python/blob/main/notebooks/01_projectile_drag.ipynb) |
| [02 · Pendulum beyond small angles](notebooks/02_pendulum.ipynb) | Harmonic approximation, period vs amplitude, elliptic integrals | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hdrosales/physics-1-python/blob/main/notebooks/02_pendulum.ipynb) |
| [03 · Planetary orbits](notebooks/03_kepler_orbits.ipynb) | Gravitation, Verlet integration, conservation laws, Kepler's 3rd law | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hdrosales/physics-1-python/blob/main/notebooks/03_kepler_orbits.ipynb) |
| [04 · Rolling race](notebooks/04_rolling_race.ipynb) | Rigid body, moment of inertia, rolling without slipping, energy | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hdrosales/physics-1-python/blob/main/notebooks/04_rolling_race.ipynb) |
| [05 · Carnot cycle](notebooks/05_heat_engines.ipynb) | Ideal gas, first law, work as area in the P–V diagram, efficiency | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hdrosales/physics-1-python/blob/main/notebooks/05_heat_engines.ipynb) |

<p align="center">
  <img src="figures/projectile.png" width="32%">
  <img src="figures/orbits.png" width="32%">
  <img src="figures/rolling.png" width="32%">
</p>

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

## How to use them

Every notebook ends with a **"Try it"** question: change a parameter, predict what will happen, then run
the cell and check. The code is deliberately short and uses only NumPy, SciPy and Matplotlib.

---
Written by [H. Diego Rosales](https://diegorosales.ar), who teaches *Física I* (Classical Mechanics and
Thermodynamics) at the Facultad de Ingeniería, Universidad Nacional de La Plata, Argentina.
More material at [diegorosales.ar/teaching](https://diegorosales.ar/teaching.html).
