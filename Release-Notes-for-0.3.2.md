These are the release notes for beluga 0.3.2.

beluga 0.3.2 was released on 8/21/2019.

## Highlights

* [#98](../../issues/98) Time is now adjoined as a state in the BVP.

* [#103](../../issues/103) Added support for numerical calculation of the control law.

* [#113](../../issues/113) Added an `initial_helper` option in `beluga.solve`

* [#196](../../issues/196) Fixed issue where epsilon-trig strategy output returned trigonomerized control instead of the original control.

* [#198](../../issues/198) Added some support for computation of analytical jacobians via `'analytical_jacobian' : True` in `optim_options`.

## Backwards compatibility breaks and deprecations

- [#98](../../issues/98) Independent variable is always appended as a state in beluga's internal BVP. Problems must now include full boundary conditions on the independent variable. i.e. `ocp.constraints().initial('t - t_0', 's')` to fix initial time at `t_0`.

- [#113](../../issues/113) The solver no longer adjusts constants based on initial guess by default. Set `initial_helper = True` to get functionality similar to versions < 3.2.

## Changes

No significant changes to modules or submodules.
