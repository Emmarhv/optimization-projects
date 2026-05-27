# Optimization and Analytics Projects

A collection of operational research projects focused on mathematical optimization using Python and the Gurobi solver.

## 🎯 Objective
The primary objective of these projects is to solve complex, real-world operational bottlenecks through mathematical programming. The models address two major domains: emergency resource allocation and optimal network routing (extensions of the Traveling Salesperson Problem).

## 🚀 What is Achieved
- **Emergency Services Optimization:** Developed a Mixed-Integer Linear Programming (MILP) model to instantly assign ambulances to accidents and route patients to hospitals, minimizing total response time and traffic congestion under strict capacity constraints.
- **Advanced Network Routing:** Extended the Traveling Salesperson Problem (TSP) across major Spanish cities. Implemented Miller-Tucker-Zemlin (MTZ) subtour elimination constraints to prevent disconnected loops.
- **Dynamic Penalties:** Integrated constraints to strictly forbid prohibited routes (e.g., road closures) and heavily penalize missing prioritized routes.
- **Geospatial Visualization:** Integrated the `folium` library to visually map the exact GPS coordinates of the final optimized routes on an interactive map.

## 🛠️ Tools & Technologies
- **Language:** Python 3.x
- **Modeling Framework:** `Pyomo` (Algebraic Modeling Language)
- **Solver:** `Gurobi`
- **Visualization:** `folium`, Jupyter Notebooks
- **Techniques:** Linear Programming (LP), MILP, MTZ Subtour Elimination, Sensitivity Analysis.

## 📖 Usage Guide

### Prerequisites
You need Python and a valid Gurobi license installed on your system.
```bash
pip install pyomo jupyter folium
```

### Running the Models
1. Clone this repository.
2. Open the Jupyter Notebooks located in the `/Linear_Discrete_Model` and `/Network_NonLinear_Models` directories.
3. Update the Gurobi license path within the code to match your local installation.
4. Execute the cells to solve the models and generate the route maps.
