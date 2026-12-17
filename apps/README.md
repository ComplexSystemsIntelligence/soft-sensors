# Interactive apps

The nine browser-based apps of *Soft Sensors in Practice*. Each is a self-contained HTML page that needs no
installation and no internet connection: in the web book it is embedded in its chapter, but it can also be
opened directly. Parameters are set with sliders, and the result appears immediately, so that the behaviour
of each method can be explored as well as read about.

| Chapter | App | Open |
|---|---|---|
| 3. Preparing data | Aligning laboratory results with process data | [lab-alignment](https://complexsystemsintelligence.github.io/soft-sensors/apps/lab-alignment.html) |
| 5. Data-driven models | PLS: how many components? | [pls-components](https://complexsystemsintelligence.github.io/soft-sensors/apps/pls-components.html) |
| 6. Hybrid models | Residence-time mixing: why the product lags behind the recipe | [hybrid-mixing](https://complexsystemsintelligence.github.io/soft-sensors/apps/hybrid-mixing.html) |
| 7. Reconciliation and fusion | Data reconciliation and gross error detection | [reconciliation](https://complexsystemsintelligence.github.io/soft-sensors/apps/reconciliation.html) |
| 8. Validation | Conformal prediction intervals under drift | [conformal](https://complexsystemsintelligence.github.io/soft-sensors/apps/conformal.html) |
| 11. Monitoring | Residual control charts: λ, L and the average run length | [ewma-chart](https://complexsystemsintelligence.github.io/soft-sensors/apps/ewma-chart.html) |
| 11. Monitoring | Applicability domain: Hotelling T² and SPE in two dimensions | [applicability-domain](https://complexsystemsintelligence.github.io/soft-sensors/apps/applicability-domain.html) |
| 12. Adaptation | Bias update: gain, laboratory noise and step changes | [bias-update](https://complexsystemsintelligence.github.io/soft-sensors/apps/bias-update.html) |
| 18. Industrial practice | Soft sensor economics: the same-limit rule | [soft-sensor-economics](https://complexsystemsintelligence.github.io/soft-sensors/apps/soft-sensor-economics.html) |

## Structure

The apps use no external libraries: the shared style comes from `common.css` and the helper functions
(random number generator, axes, scales) from `common.js`. A new app follows the same pattern and is embedded
in a chapter with the `{{< app name >}}` shortcode.
