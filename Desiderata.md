# 'Desiderata' for metaprob, the artifact and the project

[JAR's glossary: A desideratum is something that somebody said they
wanted, so has no normative force.  A requirement is normative; bad
things happen if they're not met.  The following are talking points,
not commitments.]

### Separation of concerns
Should be possible to express model specification and inference method independently.
  (issue #85)

### Small
  - easy to use with host languages (e.g. clojure/clojurescript) 
      #78
  - both its use and its implementation
  - formal specification
  - verification
  - simple inference programs (e.g. compact dispatch logic) 2

### Help in teaching about this stuff: probabilistic modeling and inference,
  as well as how probabilistic programming language implementations work
    [Important: When we talk about teaching, who do we imagine is
      typically being taught (in each case)?]

### Can be used in enterprise deployment ('smart data pipelines')

  - I don't quite get this one.

### Tool to support research in AI and cognitive science
  - make it easier for people to do inference with interesting models,
     e.g. theory of mind
  - RL (??)
  - causal reasoning

### Support experiments with new approaches to inference
  - multi-paradigm, e.g. combine symbolic and probabilistic reasoning
  - interpreter as model
  - probabilistic meta-programming (e.g. via synthesis, reflection,
      code generation)
    (introspect on execution traces)

### Give maximum flexibility of inference algorithms
  - allow expression of as many classical inf algs as possible
      (rejection, importance, MH, belief prop, enumeration, HMM, ...)
  - (ergo, coherent compositional semantics w.r.t. trace distributions
    and generative functions) 2
  - multiple views of the important entities 2
  - **Question:** Alexey's version privileges a particular inference 
    signature (intervention trace, target trace, output trace, score).
    Is this a particularly important case, or just one form among many,
    or both?

### Should provide data transparency
I think there may be something to say here, but I don't know
what it is.  Something about formal semantics and interpreters and data.
[notes](Data-transparency-notes)

## Sources
  - 1 metaprob poster (if not otherwise attributed)
  - 2 alex
  - 3 alexey's design-choices document



## Junkyard

Trace address control #89

Is reimblementability a goal (e.g. outside of _either_ java or JS)?
