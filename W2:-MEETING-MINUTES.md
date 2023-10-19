**Date:** 26/09/2023 \
**Time:** 15:00-15:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Picked Tue 3pm as the weekly meeting slot
2. Set up GitHub for project and added supervisor as collaborator
3. Read supervisor's project guide 
4. Looked into Chen et al. (2022) from the proposal in detail
5. Read other relevant papers, found Silva et al. (2022) particularly interesting

### Issues discussed

**Admin:**
* Meeting next week (3rd October) reschedule to 10:30am

**Project scope:**

* Not as extensive as Chen et al. (2022) (i.e. no need to consider vectorisation method AND alignment method AND different relations)
* Medium complexity that can be limited further if necessary (things taking longer than expected) or extended (things easier than expected or wanting to dive deeper into something)
* If aligning multiple ontologies, limiting from 28 to e.g. 5 might make it feasible

**Evalutation/Benchmarks:**

* Evaluating performance against (semi-automated) Mondo might be a bit weird when looking at equation relation, but more interesting with subsumption relation
* Don't need to strive for state-of-the-art
* Key comparison to make is performance with vs without what I'm developing; can also compare with other papers but only if comparable (identical set-up)

**Approach to building on existing papers:**

* Where code available, justify reusing it by outlining in lit review that my project is "inspired by" that paper, and very clearly specifying the modifications/additions
* If using smaller dataset (e.g. GO slims instead of full version), don't directly compare to the numbers in their paper, but if doing very similar things, can rerun their code on my smaller dataset to compare

**Possible subtopics to investigate:**

* Subsumption interesting because it can tell you where to link an entity in a KG, even if it doesn't directly correspond to anything
* For subsumption idea consider comparing with siblings too, not just the parent
* Holistic (e.g. incremental) vs pairwise strategy for >2 ontologies (can include "personalised medicine" by including ontologies of both molecular and clinical data, see Silva et al. 2022)
* Effect of clustering ontology subgraphs before finding mappings to reduce naive mappings (e.g. homonyms)


### Next objectives

1. Continue literature surveying (look at datasets used too)
2. Try to get more concrete idea of what exactly to work on