# COMSOL-Passive-Micromixer-Simulation
3D CFD and mass transfer simulation of a topology-optimized passive micromixer with circular baffles in COMSOL Multiphysics, analyzing laminar mixing efficiency and pressure drop across Re = 0.2 to 100.
# 3D CFD Simulation of a Topology-Optimized Passive Micromixer

![COMSOL](https://img.shields.io/badge/COMSOL-Multiphysics-blue)
![Physics](https://img.shields.io/badge/Physics-Laminar%20Flow%20%26%20Species%20Transport-teal)
![Domain](https://img.shields.io/badge/Domain-Microfluidics%20%2F%20Lab--on--a--Chip-green)

A 3D numerical simulation and performance analysis of a **Passive Micromixer** equipped with topology-optimized circular baffles, modeled in **COMSOL Multiphysics**. The study investigates how geometric obstructions induce chaotic advection to overcome slow molecular diffusion in low-Reynolds laminar regimes ($Re = 0.2$ to $100$).

---

## 📌 Problem & Modeling Methodology

In microfluidic Lab-on-a-Chip devices, low Reynolds numbers restrict fluid flow to the laminar regime, making species mixing heavily reliant on slow molecular diffusion. By introducing **12 circular baffles** generated via Boolean operations in a 3D Y-junction microchannel, transverse secondary flows and stretching/folding of fluid layers are induced.

### Governing Equations
* **Fluid Flow (Steady, Incompressible Laminar Navier-Stokes):**
  $$\nabla \cdot \mathbf{V} = 0$$
  $$\rho (\mathbf{V} \cdot \nabla)\mathbf{V} = -\nabla P + \mu \nabla^2 \mathbf{V} + \mathbf{f}$$
* **Mass Transfer (Convection–Diffusion Equation):**
  $$\mathbf{V} \cdot \nabla C = D \nabla^2 C$$
* **Quantitative Mixing Performance (Mixing Index):**
  $$MI = 1 - \sqrt{\frac{\int_A (c - \bar{c})^2 \, dA}{A \cdot \bar{c}(1 - \bar{c})}}$$
  *(where $MI = 0$ indicates complete segregation and $MI = 1$ represents ideal homogeneous mixing)*

---

## ⚙️ Simulation Setup & Numerical Details

* **Geometry:** 3D Y-shaped inlet microchannel integrated with 12 circular baffles extruded along the channel height.
* **Boundary Conditions:** Two separate fluid inflows ($c_1 = 1\text{ mol/m}^3$ and $c_2 = 0\text{ mol/m}^3$), zero-gauge pressure outlet, and no-slip channel walls.
* **Meshing & Solver:** `Free Tetrahedral` mesh enhanced with **Boundary Layers** and **Corner Refinement** near baffle edges to resolve steep velocity and concentration gradients, solved using a Segregated solver with an Algebraic Multigrid (AMG) preconditioner.

---

## 📊 Key Findings

1. **Advection-Driven Mixing:** Local flow acceleration through baffle constrictions creates low-velocity recirculation zones and 3D streamline twisting, shifting the outlet concentration smoothly toward the ideal homogeneous mean ($0.5\text{ mol/m}^3$).
2. **Mixing vs. Pressure Drop Trade-off:** While the 12-baffle configuration significantly enhances the Mixing Index across $Re = 0.2 - 100$, the added hydraulic resistance increases overall pressure drop—highlighting the practical pumping power trade-off in microfluidic chip design.

---
*Developed as a team course project for **Heat Transfer** at **Sharif University of Technology** (Spring 2026 / 1405).*
