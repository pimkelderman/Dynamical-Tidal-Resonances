# Dynamical-Tidal-Resonances

The data in [filename] contain lists {{"n", "k", "m", "s"}, {"a", "p", "e", "x", "Omega_td"}, {"dE", "dL", "dQ"}} for one resonance (n,k,m,s) over a parameter space in (a,e,x) with a grid of 20x20x10 for 12 values of Omega_td (perturbers BL frequency), prograde and retrograde separately.

"eEq=1, eB=1, eEo=0" This just means that it used only the **quadropole** electric and magnetic tidal moments. (and not yet higher multipole order or PN order)

In the static case, we set m3 = 1 and b = 1, meaning that you still have to mulitply the data by m3/b^3. (where m3 is mass of the perturber, and b is distance to the perturber, all in geometrized units)

For this dynamic case data it works similar: 
1. For your desired system, use m3 and b to calculate Omega_td (Omega_td = Sqrt[(1+m3)/b^3]) ). Use this Omega_td to get your data.
2. For this data then :
      - When a resonance has k+m = even,   multiply by m3/b^3. 
      - When a resonance has k+m = odd,    multiply by m3/b^3 * Sqrt[ (1+m3)/b ]  

**Important:** This data is for perturber inclination \theta_y = \pi/4 
