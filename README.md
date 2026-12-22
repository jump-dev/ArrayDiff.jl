# ArrayDiff

| **Build Status** |
|:----------------:|
| [![Build Status][build-img]][build-url] [![Codecov branch][codecov-img]][codecov-url] |

`ArrayDiff` is a generalization of `MOI.Nonlinear.ReverseAD` to a computational graph with array nodes.
It also contains a package extension of [DifferentiationInterface.jl](https://github.com/JuliaDiff/DifferentiationInterface.jl) to allow using any AD backend supported by this interface in JuMP.

## Getting help

If you need help, please ask a question on the [JuMP community forum](https://jump.dev/forum).

If you have a reproducible example of a bug, please [open a GitHub issue](https://github.com/jump-dev/ArrayDiff.jl/issues/new).

## License

ArrayDiff is licensed under the MIT License (see [LICENSE](https://github.com/jump-dev/ArrayDiff.jl/blob/main/LICENSE.md)).

## Installation

To use ArrayDiff, install [Julia](https://julialang.org/downloads/), then at the Julia REPL, type:
```julia
Pkg.add("ArrayDiff")
```

## Usage

To replace the default AD backend (`MOI.Nonlinear.ReverseAD`) with `ArrayDiff.ReverseAD` with JuMP, set `ArrayDiff.Mode` as follows:
```julia
using JuMP, ArrayDiff
model = Model()
set_attribute(
    model,
    MOI.AutomaticDifferentiationBackend(),
    ArrayDiff.Mode(),
)
```

## Contributing

Comments, questions, suggestions, and improvements/extensions to the code or documentation are welcomed.
Please reach out on [Discourse](https://discourse.julialang.org/c/domain/opt), or submit an issue or contribute a PR on our [GitHub](https://github.com/jump-dev/ArrayDiff.jl).
If contributing code, try to maintain consistent style and add docstrings or comments for clarity.

## Presentations

* Adding array support for JuMP’s Automatic Differentiation at JuMP-dev 2026 by Sophie Lequeu [[slides](https://jump.dev/assets/jump-dev-workshops/2026/slides_sophie.pdf)] [[video](Adding array support for JuMP’s Automatic Differentiation)]
* Experiments with Vector-Valued Nonlinear Functions in JuMP by Benoît Legat [[slides](https://jump.dev/assets/jump-dev-workshops/2026/slides_siam_benoit.pdf)]
* Accelerating energy system optimization on GPUs by Benoît Legat [[slides](https://blegat.github.io/slides/2026_IFORS)]

[build-img]: https://github.com/blegat/ArrayDiff.jl/actions/workflows/ci.yml/badge.svg?branch=main
[build-url]: https://github.com/blegat/ArrayDiff.jl/actions?query=workflow%3ACI
[codecov-img]: https://codecov.io/gh/blegat/ArrayDiff.jl/branch/main/graph/badge.svg
[codecov-url]: https://codecov.io/gh/blegat/ArrayDiff.jl/branch/main
