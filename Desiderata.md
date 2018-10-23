'Desiderata' for metaprob, the artifact and the project

[JAR's glossary: A desideratum is something that somebody said they
wanted, so has no normative force.  A requirement is normative; bad
things happen if they're not met.]


Express model specification and inference method independently
  #85

Small
  - easy to use with host languages (e.g. clojure/clojurescript) 
      #78
  - both its use and its implementation
  - formal specification
  - verification
  - simple inference programs (e.g. compact dispatch logic) 2

Use in teaching probablistic modeling and inference
  AND PPL implementation
    [Important: When we talk about teaching, who do we imagine is
      typically being taught (in each case)?]

Use in enterprise deployment ('smart data pipelines')

Research in AI and cog sci
  - make it easier for people to do inference with interesting models
     e.g. theory of mind
  - RL (??)
  - causal reasoning

Experiment with new approaches
  - multi-paradigm, e.g. combine symbolic and probabilistic reasoning
  - interpreter as model
  - probabilistic meta-programming (e.g. via synthesis, reflection,
      code generation)
    (introspect on execution traces)

Maximum flexibility of inference algorithms
  - allow expression of as many classical inf algs as possible
      (rejection, importance, MH, belief prop, enumeration, HMM, ...)
  - (ergo, coherent compositional semantics w.r.t. trace distributions
    and generative functions) 2
  - multiple views of the important entities 2

Data introspection
  - (Definition: you can write things like: comparison, diff, copy
    with delta ('patch'), serialization without having to hook every
    damned ADT - over metaprob's uber-type, and other things don't
    participate in metaprob)   [JAR's reverse engineering of VKM]

Sources:
  - 1 metaprob poster (if not otherwise attributed)
  - 2 alex
  - 3 alexey's design-choices document



### junkyard

Trace address control #89

Is reimblementability a goal (e.g. outside of _either_ java or JS)?
