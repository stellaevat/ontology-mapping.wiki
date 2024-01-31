**Date:** 24/1/2024 \
**Time:** 13:00-13:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Fixed memory issues with Faiss by keeping it on CPU instead of GPU
2. Investigated direct matches and string edit distance between subsumption terms, to inform branching strategy
    * Barely any are identical
    * Mode of edit distance at around 10
    * Target entities (super-categories) often contained within source entities (sub-categories)

### Issues discussed

**Edit distance:**

* Mode of 10 could correspond to one additional word in the subsumer, making it into a specialised version of the parent
* Interesting insights and graphs that could be used as is when describing the problem
* No need to focus on this and branching strategy for now, can focus on getting results through my other methods

**Cross-encoder and bi-encoder (with Faiss) comparison:**

* Check if with artifical data (e.g. ones provided in the Faiss tutorial) I can run on GPU
* Even if I have to keep Faiss on the CPU it will definitely be much faster than the cross-encoder, I should just note it in the dissertation
* Faiss could even be used for negative sampling, in identifying the most difficult examples, but leave that as an idea for later
* After getting Faiss to work I can take its outputs and feed them to the cross encoder to determine the mapping, and compare that with the separate corss-encoder/bi-encoder approaches (and propose that as a method if it works well)

### Next objectives

1. Focus on Faiss to make it work and get results
2. Try to combine the Faiss bi-encoder with the cross-encoder and see what happens
