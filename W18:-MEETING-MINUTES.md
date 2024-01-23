**Date:** 17/1/2024 \
**Time:** 13:00-13:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Began experimentation with fast vector similarity search using Faiss - running into issues with memory
2. Considered holistic approach to alignment and decided against it

### Issues discussed

**Fast vector similarity search:**

* Avoid memory issues by processing sentences in batches and moving them to disk in-between

**Exact matches in equivalences (to inform branching strategy):**

* No need to consider all entities in both ontologies
    * Exact matches could be homonyms
    * Would need to consider wider context to determine equivalence
* Check for exact matches in the entities involved in the known equivalences
    * See if they correspond to correct mappings or mean something different
* Could even consider edit distance (e.g. "lung cancer" vs "lung cancers" with edit distance 1)
    * Libraries available to do this quickly
    * Get cut-off for what should be considered easy (exact match)
    * Split data between between easy/medium (close)/hard, and work on the hard ones
    * If all are easy maybe compare methods against the exact matches


### Next objectives

1. Work more with Faiss to resolve memory issues and get some results
2. Explore exact matches (directly or through edit distance) to consider branching strategy
3. Go back to literature surveying
