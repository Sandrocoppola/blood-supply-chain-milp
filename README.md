# Blood Supply Chain Optimization — Campania

Optimization of a regional blood collection and processing network using mixed-integer linear programming and heuristic algorithms.

**Academic team project · University of Naples Federico II · June 2026**

**Authors:** Alessia Abbagnano, Vincenzo Astarita, Alessandro Coppola.

## Problem

Determine which blood centers and blood stations should remain active and how donors should be assigned, minimizing logistics costs and penalties associated with capacity, productivity and regional self-sufficiency.

## Approach

- Build a geospatial instance using OpenStreetMap / OSMnx.
- Formulate a mixed-integer linear programming (MILP) model and solve it with Gurobi.
- Implement greedy and drop heuristics and compare their performance with the exact model.
- Analyze logistics costs, capacity and productivity.

## Files

- [optimization.ipynb](optimization.ipynb) — Python implementation and experimental workflow.
- [technical-report.pdf](technical-report.pdf) — detailed formulation and results (Italian).
- [requirements.txt](requirements.txt) — Python dependencies inferred from notebook imports.

## Running locally

Install dependencies with `pip install -r requirements.txt`, configure a valid Gurobi license on your own machine, and open the notebook in Jupyter. Some cells use Colab-style installation commands; adapt them to your environment if needed. The geospatial data retrieval requires internet access. No license credentials are included. Cached notebook outputs were removed for public sharing; consult the report for the original results.

## Reference

A. Diglio, A. Mancuso, A. Masone, C. Piccolo, C. Sterle, *A MILP Formulation for the Reorganization of the Blood Supply Chain in Italian Regions*, 2021.

## Attribution

Collaborative university project. All original report authors are credited; no individual work split is asserted.
