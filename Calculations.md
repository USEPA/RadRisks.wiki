RadRisk's calculations are based off a combination of cancer risk coefficients, usage function data, and survival function data, as seen in the flow below.

![](https://i.gyazo.com/bcda4e92bb84c284812e583cf81a36d7.png)

# Math

Mathematically, the calculation of the lifetime risk per unit environmental concentration for an intake up to age a is represented as:

![](https://i.gyazo.com/d3fd1dec8636920f29024fda0d41f278.png)

where S(a) is the survival function at age a, r(a) is the lifetime risk of a cancer per unit intake for an acute intake at age a, and U(a) is the usage function at age a.

# Code

In the code, since the input data for the three functions is provided as data points in tables, we use the [trapezoidal rule](https://en.wikipedia.org/wiki/Trapezoidal_rule) to perform the integration.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/f2f8cc2abd19dee769aee750928b4f3d41fc26b2)

The code for the calculations can be viewed at [CalculationsTable.tsx](https://github.com/davborre/RadRisks/blob/main/src/components/CalculationsTable.tsx).