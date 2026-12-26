# BIFMMessagePassingRules

Backward-information-filter forward-marginal (BIFM) smoothing of a linear state-space model, as
two [factor nodes](@extref MessagePassingRulesBase glossary-factor-node): [`BIFM`](@ref), a whole
time slice, and [`BIFMHelper`](@ref), which starts the chain. Use it to smooth a long linear
Gaussian chain with known matrices in two passes, without inverting a covariance at every step.

!!! warning "No free energy"
    The [Bethe free energy](@extref MessagePassingRulesBase glossary-bethe-free-energy) of a
    model with BIFM is not supported. Asking for it throws a
    [`BIFMFreeEnergyError`](@ref BIFMMessagePassingRules.BIFMFreeEnergyError); run the
    inference without it.

```@docs
BIFMMessagePassingRules
```

!!! info "Where these rules run"
    [ReactiveMP](https://reactivebayes.github.io/ReactiveMP.jl/dev/) runs these rules on a factor
    graph, which [RxInfer](https://github.com/ReactiveBayes/RxInfer.jl) builds from a
    [GraphPPL](https://github.com/ReactiveBayes/GraphPPL.jl) model. The examples here call the
    rules directly, as a test does.

## Pages

- [BIFM](@ref page-bifm): the time slice, its algorithm [`BIFMSmoother`](@ref), and the
  equations of both passes.
- [BIFMHelper](@ref page-bifm-helper): the node at the start of the chain.

## Credits

`BIFM` and `BIFMHelper` were implemented by Martin de Quincey
([@Martindeq98](https://github.com/Martindeq98)) and integrated into ReactiveMP by Bart van Erp
([@bartvanerp](https://github.com/bartvanerp)) in
[ReactiveMP.jl#35](https://github.com/ReactiveBayes/ReactiveMP.jl/pull/35). The smoother is the BIFM
of [1], a backward recursion with a time-reversed information filter and a forward recursion with
marginals, with the rule towards the input following [2].

1. H.-A. Loeliger, L. Bruderer, H. Malmberg, F. Wadehn and N. Zalmai, "On sparsity by NUV-EM,
   Gaussian message passing, and Kalman smoothing," Information Theory and Applications Workshop
   (ITA), 2016. [doi:10.1109/ITA.2016.7888168](https://doi.org/10.1109/ITA.2016.7888168)
2. F. Wadehn, "State space methods with applications in biomedical signal processing," PhD thesis,
   ETH Zurich, 2019.
   [research-collection.ethz.ch](https://www.research-collection.ethz.ch/handle/20.500.11850/344762)
