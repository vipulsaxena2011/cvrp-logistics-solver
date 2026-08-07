# 🚚 Dynamic Vehicle Routing Optimization for Suburban Freight Logistics

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)(https://colab.research.google.com/drive/16VNoE2uQodClcQm-ZtIiXOQDBQXvWUjI?usp=sharing)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![License-MIT](https://img.shields.io/badge/License-MIT-green.svg)

A hybrid optimization engine for the **Capacitated Vehicle Routing Problem (CVRP)** designed specifically for suburban delivery corridors (such as Wake County, NC). This project integrates evolutionary computing with local search heuristics and live geospatial mapping to optimize multi-stop vehicle routes while balancing payload limits, dynamic traffic congestion, and toll road settings.

---

## 📌 Project Overview

Last-mile freight logistics in rapidly expanding suburban areas face mounting challenges:
* **Dynamic Congestion:** Rapidly changing bottlenecks alter optimal travel routes.
* **Toll Road Avoidance:** High toll rates (e.g., NC-540) force a trade-off between toll costs and travel delays.
* **Vehicle Capacity Constraints:** Fleet vehicles have strict payload caps, requiring automated depot reload insertion.

This project implements a hybrid **Genetic Algorithm (GA)** seeded with a **Nearest-Neighbor (NN)** route and refined using continuous **2-Opt Local Search** convergence to generate near-optimal routes with low computational overhead.

---

## ✨ Key Features

* **Hybrid Metaheuristic Engine:** Combines greedy seeding, Genetic Algorithm crossover/mutation, and continuous 2-Opt segment reversals.
* **Live Road Network Routing:** Queries the **Open Source Routing Machine (OSRM) API** for real-world driving distances, times, and geometry.
* **Interactive Tactical UI:** Built with `ipywidgets` and `Leaflet.js` inside Google Colab, supporting dark/light UI modes and visual route overlays.
* **Dynamic Traffic & Toll Controls:** Adjustable traffic multipliers (1.0x to 1.6x) and toll corridor avoidance penalty models.
* **Capacity & Reload Logic:** Automatically schedules depot reloads when total stop demand exceeds maximum fleet capacity.

---

## 🚀 How to Run in Google Colab

1. Click the **Open in Colab** badge at the top of this page, or open [Google Colab](https://colab.research.google.com/).
2. Upload or open the notebook file (`.ipynb`).
3. Run all cells sequentially (**Runtime $\rightarrow$ Run all** or `Ctrl + F9`).
4. Use the interactive controls to:
   * Select **Personal Route Matrix** or **Distribution Fleet Loop (CVRP)**.
   * Add custom waypoints or load random preset nodes across Wake County.
   * Set vehicle capacity, traffic levels, and toll settings.
   * Click **Optimize** to execute the solver and visualize the route!

---

## 🏗️ Technical Architecture & Workflow

1. **Distance & Time Matrix:** Queries OSRM API to fetch driving matrices with real road distance and time estimations.
2. **Greedy Seeding:** Generates an initial candidate via Nearest-Neighbor heuristic to accelerate GA convergence.
3. **Evolutionary Optimization:** Evaluates route fitness over multiple generations using Order Crossover (OX) and swap mutation.
4. **2-Opt Refinement:** Performs continuous edge swapping on the elite candidate until numerical convergence ($\Delta < 10^{-6}$).
5. **Geospatial Rendering:** Maps street geometry and node sequences onto an interactive Leaflet map.

---

## 📊 Research & Benchmarking Goals (NCSEF / ISEF)

* **Optimality Gap Analysis:** Evaluating solver performance against standardized **CVRPLIB** benchmark datasets (Augerat & Christofides instances).
* **Convergence Efficiency:** Targeting sub-5-second convergence time for up to $N = 50$ customer waypoints.
* **Cost Reduction Quantification:** Measuring total distance (mi) and duration (min) improvements compared to standard Nearest-Neighbor baselines.

---

## 🛠️ Built With

* **Language:** Python 3
* **Execution Environment:** Google Colab
* **Geospatial & Routing APIs:** OpenStreetMap / OSRM API
* **Libraries:** `NumPy`, `Requests`, `ipywidgets`, `IPython.display`
* **Visualization:** Leaflet.js / OpenStreetMap

---

## 👤 Author & Acknowledgments

* **Student Researcher:** [Vipul Saxena (Panther Creek High School & Wake Tech Community College)]
* **Mentor:** Dr. Michael G. Kay (Department of Industrial and Systems Engineering, NC State University)
* **Target Competitions:** Wake Tech STEM & Engineering Fair / NCSEF (Region 3A) / ISEF
