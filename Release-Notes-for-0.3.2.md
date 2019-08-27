These are the release notes for beluga 0.3.2.

beluga 0.3.2 was released on 8/21/2019.

## Highlights

* highlight 1

* highlight 2

## Backwards compatibility breaks and deprecations

- Independent variable is always appended as a state in beluga's internal BVP. Problems must now include full boundary conditions on the independent variable. i.e. `ocp.constraints().initial('t - t_0', 's')` to fix initial time at `t_0`.

- Deprecate item 2

## Changes

* module
  * submodule
