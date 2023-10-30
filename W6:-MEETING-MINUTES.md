**Date:** 24/10/2023 \
**Time:** 15:00-15:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Connected Colab with GitHub for version control
2. Retrieved DOID and NCIT ontologies in OWL and OBO format
3. Extracted equivalence relations between the ontologies and derivded sumbsumptions from those
4. Started preparing relations for input to BERT with entity markers

### Issues discussed

**Subsumption derivation:**

* Equivalence with both node and its parent can create problems, usually indicates inexact mapping
* Could potentially keep only the one closest lexically
* For now discard any equivalences with more than one node

**Input building:**

* Many different options for what information to include in the input sentences:
    * Synonyms, descriptions, entities around node, other relations
    * Parent, child & siblins or 1/2-hop approach
    * Encode relations within the node's ontology vs to the target ontology
* Part of what the research is about, just need to try and see what works

**Entity marking:**

* Considering entity markers with entity start from _Soares et al., 2019_
* Can create new tokens, but need to let tokeniser and BERT know about them
    * Tell tokeniser to add the entity markers as tokens
    * Update BERT with the new vocabulary length
* New tokens will get meaningful embeddings through fine-tuning, unlike other tokens that have initial embedding from the pre-training
* Jake will send Colab with help on this and other BERT matters

### Next objectives

1. Look at Colab from Jake for creating new tokens
2. Prepare input sentences
3. Run with BERT to get some first results