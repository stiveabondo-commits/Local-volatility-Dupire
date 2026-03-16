# Local Volatility Modeling & Dupire's Formula

This repository implements the calibration of a local volatility surface using Dupire's formula and simulates the corresponding Stochastic Differential Equation (SDE) for derivative pricing. 

## Objective
Approximate the local volatility function from market call prices and implied volatilities, and verify the model through Monte-Carlo simulations.

## Key Features
- **Implied Volatility Extraction:** Brent's method to invert the Black-Scholes formula.
- **Finite Differences:** Computation of spatial and temporal derivatives on the implied volatility surface to prevent numerical instabilities.
- **2D Interpolation:** Continuous pricing surface calibration.
- **SDE Simulation:** Euler-Maruyama scheme for local volatility dynamics.

## Technologies
`Python`, `NumPy`, `SciPy`, `Matplotlib`, `Stochastic Calculus`
