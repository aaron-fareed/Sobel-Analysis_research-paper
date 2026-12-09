Sobol Sensitivity Analysis & PSO for Porous Fin Models

About This is my first-year research repository where I am learning and implementing Sobol sensitivity analysis and Particle Swarm Optimization (PSO) in Python to assist Dr. Rekha G. Pai (Department of Mathematics, MIT Manipal) with her heat transfer research on porous fins.

What this project does Using simulation data from numerical porous fin models, the goal is to figure out which physical parameters actually drive fin efficiency and heat transfer rate, and then optimize those parameters.

Inputs we are analyzing:
- Nc: Convective parameter
- Nr: Radiation parameter
- S: Moving parameter
- M: Magnetic parameter
- Bi: Biot number

Outputs:
- Heat transfer rate / heat flux
- Fin efficiency

Workflow
1. Take the simulation dataset (1,000 to 5,000 combinations of Nc, Nr, S, M, and Bi).
2. Run Sobol sensitivity analysis (first-order and total-order indices) to see which parameters have the biggest individual and combined
   impact on efficiency.
4. Visualize the parameter rankings and interactions.
5. Use Particle Swarm Optimization (PSO) to find the parameter combinations that give the best thermal performance.

Tools I am using
- Python
- NumPy, Pandas, SciPy, Matplotlib, and SALib
