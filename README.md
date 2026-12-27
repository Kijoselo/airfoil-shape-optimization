# Airfoil shape optimization with PARSEC and XFOIL

Python notebooks that describe an airfoil with PARSEC parameters, change its shape, and use XFOIL to search for a higher lift-to-drag ratio (Cl/Cd).

## Notebooks

| Notebook | Airfoil | Method |
|---|---|---|
| `notebook simuacion.ipynb` | NACA 2412 | Tests combinations of 3 parameters and ranks them by mean Cl/Cd |
| `Eficiencia de todas las combinaciones.ipynb` | NACA 0015 | Varies 8 parameters, first with a sweep and then with dual annealing, a form of simulated annealing |

## How it works

1. Fit a six-term polynomial to each side of the airfoil.
2. Calculate its PARSEC parameters, such as leading-edge radius, thickness and trailing-edge angles.
3. Scale those parameters and rebuild the airfoil.
4. Run XFOIL over a range of angles of attack.
5. Average Cl/Cd and use it to compare shapes.

## Saved results

| Case | Reynolds number | Angles of attack | Best mean Cl/Cd |
|---|---|---|---|
| NACA 2412, parameter sweep | 317,540 | 1° to 7° | 67.1 |
| NACA 0015, dual annealing (16,208 evaluations) | 74,290 | 0° to 20° | 32.5 |

The two cases use different conditions, so their values cannot be compared.

## Limitations

- XFOIL only saves the angles where it converges. Two shapes may therefore be averaged over different angles.
- The notebooks do not record the mean Cl/Cd of the original airfoils, so these results do not show how much the shapes improved.
- The NACA 0015 notebook was run in separate sessions. Some cells show errors, and the saved optimum is outside the search limits now in the code, so it came from an earlier setup.
- The results come from XFOIL only. They have not been checked with CFD or experiments here.

## How to run

1. Install the packages:

   ```
   pip install numpy scipy sympy pandas matplotlib tqdm psutil jupyter
   ```

2. Get [XFOIL](https://web.mit.edu/drela/Public/web/xfoil/) and put `xfoil.exe` in this folder.
3. Create the folders `results`, `results_opt`, `0015/barrido` and `Evalue_it`.
4. Open a notebook and run the cells in order. The full sweeps run XFOIL thousands of times, so reduce the ranges for a first test.

The notebooks were developed on Windows. Their text and comments are in Spanish.

## Author

José Antonio Parada Marín · [GitHub](https://github.com/Kijoselo)
