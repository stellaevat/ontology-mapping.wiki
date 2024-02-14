**Date:** 7/2/2024 \
**Time:** 13:00-13:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Got Faiss working in conjunction with the bi-encoder
2. Per-instance analysis shows weird terms ranked
3. Plotted results as histogram of ranks of correct match: results pretty bad, dispersed over entire rank range

### Issues discussed

**Experiments:**

* Entity marker use
* Negative sampling (e.g. relatives, entities ranked higher by Faiss)
* Feature engineering (e.g. include parents etc.)

**Evaluation:**

* Compare cross- and bi-encoders based on f1-score (which can be outlined in the Implementation chapter)
* Compare results from experiments on Faiss based on the ranking (e.g. with MRR) (which will be presented in the Results chapter)
* Evaluate Faiss results based on ranking immediately, as well as after re-ranking with the cross-encoder
* Analyse weird-seeming ranks and targets, to determine if something is wrong with the process or the equivalence encoded in the ontology

### Next objectives

1. Investigate weird mappings (e.g. personality disorder - carcinoma subsumption) to see what went wrong
2. Decide experiments to run and finalise research questions
3. Can start looking at papers again slowly
