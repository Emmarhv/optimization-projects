# Optimization and Analytics Projects

This repository contains two major university assignments focused on mathematical optimization using Python, **Pyomo**, and the **Gurobi** solver. These projects address realistic operational problems through mathematical programming, focusing on resource allocation, network optimization, and non-linear modeling.

## 📊 Tech Stack
- **Python 3**
- **Pyomo** (Algebraic modeling language)
- **Gurobi** (Optimization Solver)
- **Jupyter Notebook**

## 📁 Repository Structure

### 1. Linear and Discrete Models (`/Linear_Discrete_Model`)
**Project: Emergency Services Network Problem**
When a major accident or disaster happens, emergency resources need to be allocated instantly, but you can't just send every ambulance to the closest hospital without causing a bottleneck. This optimization model is designed to efficiently allocate emergency resources.

- **Objective:** Minimize the total response time and traffic congestion.
- **Problem Statement:** Ambulances must be assigned to accidents, and patients must be transported to hospitals.
- **Constraints:** We had a set of accidents with specific resource demands, available ambulances at different bases, and hospitals with admission limits. We enforced strict logical binary constraints (e.g., an ambulance can only be assigned to one accident, and a specific accident's patients must be sent to hospitals proportionally).
- **Techniques Used:** Linear Programming (LP), Mixed-Integer Linear Programming (MILP), and sensitivity analysis.

### 2. Network and Non-Linear Models (`/Network_NonLinear_Models`)
**Project: Advanced Routing and Traveling Salesperson**
This project extends the classic Traveling Salesperson Problem (TSP). We modeled a transportation network across major Spanish cities (Madrid, Barcelona, Valencia, Seville, Zaragoza, Bilbao, Granada) to find the absolute minimum-cost route that visits every node exactly once.

- **Objective:** Find the optimal sequence of cities that balanced the lowest cost with strict routing penalties.
- **Challenges:** A naive network model will often just create disconnected mini-loops between cities. We had to implement MTZ (Miller-Tucker-Zemlin) subtour elimination constraints using auxiliary continuous variables to force a single, continuous valid route.
- **Constraints:** In logistics, sometimes a route is strictly prohibited (e.g., road closures) or highly prioritized (e.g., existing contracts). We had to modify the objective function and add constraints to penalize not taking prioritized routes, and completely forbid taking prohibited routes.
- **Visualization:** We integrated the `folium` library to visually map the exact GPS coordinates of the final route on an interactive map.

## ▶️ How to Run
1. Ensure you have Python installed along with the required libraries:
   ```bash
   pip install pyomo jupyter folium
   ```
2. You will need a valid **Gurobi** license and installation.
3. Update the license file path inside the notebooks depending on your local Gurobi setup if necessary.
