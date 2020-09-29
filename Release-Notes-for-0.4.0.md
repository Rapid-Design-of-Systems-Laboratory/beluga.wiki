# Highlights
- Overhauled structure of `Problem` class to avoid unnecessary conversions between strings and SymPy exprssions
    - Introduced classes for problem components to replace the need for dictionaries, ease sympifications, and 
    - Combined purposes of `BVP` and `SymProb`
- Reworked jit compilation, mapping functions, and `NumericProblem` (Formally `FuncProblem`)
- Introduced LocalCompiler class to `sympify`, `lambdify`, and jit compile functions respecting local symbols and functions
- Added support for custom functions and 1D spline tables
- Improved speed of scaling functions

# Backwards compatibility breaks and deprecations
- Changed names of control methods to be clearer: `'icrm'` -> `'differential'`, `'pmp'` -> `'algebraic'`
- `differential` control method now default
- Analytical Jacobians now default