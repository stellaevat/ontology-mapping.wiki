**Date:** 19/12/2023 \
**Time:** 15:00-15:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Fully implemented custom bi-encoder that classifies inputs based on cosine-similarity (currently at 0.95 cut-off) with custom training loop to accommodate double inputs
2. Updated negative sampling to include only targets that are used in positive examples
    * No obvious effect on performance
3. Experimented with input formats
    * Entity name: performance not great (0.4-0.5 f1-score)
    * Entity and parent name: performance amazing (>0.9 f1-score)
    * Entity name and definition (performance improving with each epoch, about 0.7 f1-score at 3rd iteration)

### Issues discussed

**Tuning:**

* Only epochs, batch size and learning rate can be tuned
* Can use a standard parameter grid (e.g. up to 10 epochs, learning rates around 1e-5 to 1e-3, batch size usually determined by available memory)
* Consider early stopping based on validation loss stop, if it doesn't significantly improve over a certain number of epochs (Hugging Face has a way to load the best model at the end, in case the loss has actually gotten worse)
* Re-tune for every experiment I want to try, but may be able to reduce range for the parameters along the way, if I see that certain ranges are definitely not working
* Useful to produce plots for each parameter along the way

**Bi-encoder in practice:**

* Model for source/target entities could be the same (e.g. using source/target tags), so compare what happens if it's the same or separate
* Can apply liner layer on top of the cosine-similarity so it can be tuned by the optimiser, rather than hardcoding an arbitrary cut-off
* Write a method for returning just the embeddings so their similarities can be computed
* Look at Fast Vector Similarity Library or Facebook AI Similarity Search (Faiss) for fast similarity computation across many embeddings
* Top results from Faiss could then be classified by cross-encoder for better mapping

**Alignment strategy:**

* Can implement branching strategy, where very similar or identical entities/names exist in both ontologies then they are mapped directly, and deep learning model is only applied to the more difficult cases
* Think about how branching can also handle different types of mappings e.g. equivalence or subsumption because no equivalence found etc.
* Can experiment with a holistic approach of considering what the nearby entities are mapped to when deciding where to map each entity, instead of individual decisions

### Next objectives

1. Look into fast vector similarity libraries and decide if I want to move in that direction
2. Think about branching strategy and decide if I want to move in that direction
3. Literature survey for holistic alignment approaches (if any) and decide if I want to move in that direction
