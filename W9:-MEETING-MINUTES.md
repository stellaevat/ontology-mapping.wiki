**Date:** 14/11/2023 \
**Time:** 15:00-15:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Experimented with different parameters but realised classifier was actually performing (overly) well already
2. Worked through Colab on custom models
3. Started implementing own custom model (just a normal classifier for now, later to become a bi-encoder)

### Issues discussed

**Negative sampling ideas:**

* Instead of pairing each source entity with a random target entity anywhere in the target ontology, sample from target positives (i.e. other entities' equivalences) -  in itself should make problem more difficult for classifier
* Can also use real target's relatives as negative example, because lexically similar but still not optimal - should make it much harder
* When piciking randomly, ensure the real equivalence is not accidentally selected as a negative target


**Minimising randomness:**

* Sources: Final layer randomly initialised, minibatches shuffled in random order, GPU parallelism
* Minimisation: set random seed for all Python, NumPy, PyTorch, maybe also Hugging Face  (or run with multiple seeds and produce distributions)
    

**Entity alignment:**

* Definitely unrealistic with cross-encoder
* Bi-encoder has a much better chance time/computation-wise
* Bi-encoder will not be as accurate, but can investigate how well we can get it to perform (/ how close to a cross-encoder)

### Next objectives

1. Continue implementing custom model for bi-encoder
2. Improve negative sampling and see how that affects performance
