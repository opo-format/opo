# Walls on splines and ellipses

A wall path is made of lines and arcs (proposal 0013). A free curve, such as a spline or a part of an ellipse, is not one of those. The format does not take a spline as a wall path, and the engine does not change that. Your application fits the curve with lines and arcs, and picks how close the fit must be.

## The call

```rust
// A quarter of an ellipse as a rational quadratic: degree, knots, control points, weights.
let fit = opo_engine::fit_nurbs(2, &knots, &points, &weights, 0.001)?;   // 1 mm
println!("{} arcs, at most {:.4} m off", fit.pieces, fit.max_deviation);
let path = fit.to_path_json();   // {"type": "path", "segments": [{"arc": {...}}, ...]}
```

- `fit_arcs(&curve, tolerance)` does the same for a curve that already has pieces (lines and arcs are kept; each spline is replaced).
- The result is lines and arcs only. Where two arcs meet they have the same direction, so the layers of the wall have no corner there.
- `max_deviation` is the largest distance found from a point of the curve to the fitted one, measured at 32 points on every part. It is never above the tolerance you gave.
- It is refused, with a reason, for a curve that is not in a horizontal plane, a tolerance of 1 µm or less, or a curve that needs more than 4096 arcs for the tolerance.

## Choosing the tolerance

A smaller tolerance gives more arcs. For a quarter ellipse with semi-axes 4 m and 2 m, 1 cm gives 6 arcs, 1 mm gives 14 and 0.1 mm gives 26. A wall drawn at 1:50 shows nothing finer than about 1 mm. Walls and joins cost more with many short arcs, so use the loosest tolerance your user accepts, and tell them the deviation.

## What it does not do

The file keeps the arcs, not the spline. If your user later edits the spline, fit it again. The format is not changed by this page; it describes what an application can do today.
