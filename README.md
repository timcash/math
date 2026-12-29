# math

Fit a line to a set of points and predict a new value in [Blood](https://github.com/anomalyco/blood). The library uses ordinary least squares with two passes over the data and no heap allocations.

## Run the example

Install [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23) and Clang 16 or newer. There are no package dependencies.

```sh
git clone https://github.com/timcash/math.git
cd math
blood run math.demo.main
```

The [demo](main.blood) fits the four points (0, 1), (1, 3), (2, 5), and (3, 7) from [BloodSpark’s regression example](https://github.com/gl00mt1t4n/bloodspark#example). It solves for the slope and intercept directly.

```text
Fit: y = 2.0x + 1.0
Prediction at x = 4: 9.0
```

Try changing the last point to (3, 8) in `main.blood` and running the demo again. The fitted line now predicts 10 at x = 4.

## How it works

[math.fit_line](lib.blood) takes a slice of `math.Point` values with `f64` coordinates. It centers the data, then divides the sum of paired deviations by the sum of squared x deviations. The resulting line passes through the mean point. Use `math.predict(line, x)` to evaluate it.

| Error | When it occurs |
| --- | --- |
| `TooFewPoints` | The sample has fewer than two points. |
| `ConstantX` | All x coordinates are equal, so the slope is undefined. |
| `OutOfRange` | A coordinate or intermediate result is non-finite, or the squared x deviations underflow to zero. |

## Check the project

```sh
blood check
blood lint
blood test --release
```
