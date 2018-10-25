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
  - Roughly speaking, data transparency means that all data bottoms out
    in scalars (things with simple structure, like numbers).  There are no encapsulations (e.g. functions)
    that can't be broken by some hammer that is provided (perhaps behind
    glass).
  - The following is JAR's reverse engineering of what VKM has said,
    and of the Metaprob design as inherited from Alexey.
    It is not something JAR has committed to or necessarily even 
    cares about personally.  I think it might be nice
    to have full data transparency - 3-Lisp, for example, has it - but
    if there is no application for it that we care about, then
    it is foolish to spend much time thinking about it.
  - First, observe that a formal semantics (see above) will have a domain or 'uber-type' for all
    possible data values (expressible values), and it will have
    an enumeration of all of its possibilities.  For each type,
    For a semantics in the operational style,
    the language will have introduction and elimination primitives.
    which have to be reversible (you can reconstruct (introduce) 
    any compound datum from its (eliminated) parts), and which the semantics will specify.
    The denotational style is a bit more general but relies on a _fixed_
    set of irreversible mathematical constructions such as lambda abstractions - 
    not arbitrary data abstraction.
    *So...*
  - We might imagine the possibility that some meta-circular interpreters
    will share this aspect of the structure of a formal semantics -
    it will have an uber-type grounded.  (I'm just trying to repeat something
    I thought I heard VKM say about the connection between semantics and data - just the unreliable messenger.)
    That is, it will reflect not only on interpreter states, but on data
    that might in other setting be encapsulated.
  - To understand this idea, consider a few common operations
    that would be enabled by data transparency: 
       - equality checking
       - 'diff' (summarizing the differences between two data values)
       - 'patch' (the inverse of 'diff')
       - search - does a given scalar occur in a given datum?
       - debuggers, inspectors
       - serialization
       - garbage collection
  - In languages like Java, these operations are provided without
    being comprehensive over all types, and when they are provided
    they require special methods on those classes that participate.
    This is very different from how a formal semantics works: the
    semantics is comprehensive - it knows about _everything_.

## Sources
  - 1 metaprob poster (if not otherwise attributed)
  - 2 alex
  - 3 alexey's design-choices document



## Junkyard

Trace address control #89

Is reimblementability a goal (e.g. outside of _either_ java or JS)?
