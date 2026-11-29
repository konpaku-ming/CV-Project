# 3D Object Planner

A **header-only**, SIMD-accelerated 3-DOF (x, y, theta) motion planner for
moving a single rigid object through a tabletop scene of obstacle point
clouds. Drop the headers into any C++ project, or use the bundled
nanobind Python module.

## Features

- **Header-only C++17**: `#include <object_planner/object_planner.hpp>` —
  no built library required for downstream consumers.
- **Sphere-vs-sphere collision with per-cloud inflation**: every
  obstacle point is treated as a sphere of configurable radius. The
  object is decomposed into a BVH of bounding spheres; only the leaves
  are consulted at query time.
- **Genuinely SIMD inner loop**: obstacle points live in a
  structure-of-arrays BSP tree; the per-leaf distance check is a single
  `xsimd::batch<float>` reduction (8-wide on AVX2, 4-wide on NEON).
- **RRT-Connect**: fast bidirectional planning for a first feasible path,
  plus a VAMP-style `Simplifier` to shorten it.
- **BIT\***: anytime, asymptotically optimal planning that minimises a
  failure-aware cost function, with an opt-in deterministic cost-aware
  shortcut for sparse keyframes.
- **nanobind Python module**: lightweight bindings, no pybind11
  dependency.

## C++ integration (header-only)

```cmake
add_subdirectory(third_party/object_planner)
target_link_libraries(my_target PRIVATE object_planner::object_planner)
```

```cpp
#include <object_planner/object_planner.hpp>
using namespace object_planner;

auto tree = SphereTreeBuilder::build(object_points);
BatchedCollisionChecker checker(tree, obstacle_points, /*point_inflation=*/0.012f);

// First feasible path, then shortened.
RRTConnectPlanner planner(&checker, bounds_min, bounds_max);
auto path = planner.plan(start, goal, RRTConnectPlanner::PlanParams{});
Simplifier simplifier(&checker, bounds_min, bounds_max);
path = simplifier.simplify(path, SimplifySettings{});
```

Required: Eigen 3.3+ and a C++17 compiler. `xsimd` is fetched
automatically via `FetchContent` when you `add_subdirectory()`.

## Planning against a cost function (BIT\*)

`BITStarPlanner` returns the cheapest path it can find rather than the first
feasible one. An edge costs its weighted-SE(2) base length plus the XY line
integral of a direction-independent failed-pose density and a
direction-conditioned failed-transition density. Rotation keeps its normal
base cost but does not accumulate extra failure-aware cost.

```cpp
// Failed poses penalise every direction through a region. Failed transitions
// add cost near their segment when a candidate edge follows their direction.
std::vector<Config> cost_context = {{0.4, 0.1, 0.0}, {0.9, -0.2, 1.57}};
std::vector<FailedTransition> failed_transitions = {
    {{0.4, 0.1, 0.0}, {0.6, 0.1, 0.0}}};
StateCostSettings cost_settings;
BITStarPlanner planner(&checker, bounds_min, bounds_max, cost_context,
                       cost_settings, failed_transitions);
BITStarPlanner::PlanParams params;
params.shortcut_simplification.enabled = true;
params.shortcut_simplification.max_relative_cost_increase = 0.0;
params.shortcut_simplification.absolute_cost_tolerance = 1e-9;
auto path = planner.plan(start, goal, params);
const double raw_cost = planner.raw_solution_cost();
const double returned_cost = planner.solution_cost();  // infinity if no path
const auto &shortcut_stats = planner.simplification_stats();
```

`CostFunction::state_cost` retains the bounded XY-only Gaussian field around
`cost_context`. `CostFunction::edge_cost` additionally evaluates the distance
to each recorded transition segment and the angle to its ordered direction.
Both densities are finite and non-negative, so the geometric
`heuristic_cost` remains an admissible lower bound. Failed-pose theta values
remain metadata; `theta_sigma` is retained as an ignored compatibility field.

BIT\* normally returns its raw search-tree parent chain. When
`shortcut_simplification.enabled` is true, one deterministic farthest-first
pass returns an ordered subsequence of those waypoints. A non-adjacent edge
is accepted only if it is collision-free and its failure-aware cost stays
within the replaced raw subpath's budget. There is no B-spline step and no
claim that the greedy result has the globally minimum waypoint count.

The default remains disabled for backwards compatibility. With the
recommended conservative values above, the returned path satisfies

```text
returned_cost <= raw_cost + 1e-9
```

and any failed final validation falls back to the already revalidated raw
path. `solution_cost()` always describes the path actually returned;
`raw_solution_cost()` preserves the pre-shortcut diagnostic.

From Python, poses and ordered transitions are separate lists:

```python
failed_pose = opp.Config(0.4, 0.1, 0.0)
failed_transition = opp.FailedTransition(
    start=failed_pose,
    goal=opp.Config(0.6, 0.1, 0.0),
)
planner = opp.Planner(
    ...,
    cost_context=[failed_pose],
    failed_transitions=[failed_transition],
)
params = opp.BITStarParams()
shortcut = opp.CostAwareShortcutSettings()
shortcut.enabled = True
shortcut.max_relative_cost_increase = 0.0
shortcut.absolute_cost_tolerance = 1e-9
params.shortcut_simplification = shortcut

path = planner.plan_bit_star(start, goal, params)
raw_cost = planner.bit_star_raw_solution_cost()
returned_cost = planner.bit_star_solution_cost()
stats = planner.bit_star_simplification_stats()
print(stats.status, stats.raw_waypoints, stats.returned_waypoints)

# Update feedback between complete plan() calls without rebuilding the BVH.
planner.set_failure_context(
    failed_poses=[failed_pose],
    failed_transitions=[failed_transition],
)
```

## C++ tests

```bash
cmake -S . -B build -DOBJECT_PLANNER_BUILD_TESTS=ON -DOBJECT_PLANNER_BUILD_PYTHON=OFF
cmake --build build -j
ctest --test-dir build --output-on-failure
```

## Python install

Build into a virtual environment; the extension is compiled on install, so
you need a C++17 compiler and Eigen 3.3+ on the system.

```bash
python3 -m venv .venv && source .venv/bin/activate   # or: uv venv && source .venv/bin/activate
pip install -e .                                     # editable build
```

## Run the demo

The demos render with Open3D, which is not a library dependency:

```bash
pip install open3d
python examples/run_rrtc_planner.py   # RRT-Connect + simplify
python examples/run_bit_star.py       # BIT*, sweeping the batch budget
python examples/run_bit_star_cost.py  # failure-aware BIT* + cost-aware shortcut
```

`run_bit_star.py --no-viz` plans and prints without opening a window.
