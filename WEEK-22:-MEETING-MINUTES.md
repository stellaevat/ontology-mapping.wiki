**Date:** 14/2/2024 \
**Time:** 15:30-16:00 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Discovered and resolved issue with dataset labels (1 for positive and 0 for negative examples)
2. Plotted improved results with corrected labelling, with H@1, H@10, H@50 and MRR computed
3. Went back to BERTSubs and compared our methods

### Issues discussed

**How to evaluate Faiss:**

* Assume that anything not encoded in the ontology as an equivalence is not equivalent (not really true, but can state that this assumption is made)
* Present results on the test set, but for this part of the evaluation the entire target ontology should ideally be the database:
    * If MRR computation is computationally infeasible on the entire ontology then consider other metrics like H@10, NDCG etc. (they all have their strengths and weaknesses/criticisms)
    * Could justify not using the entire ontology (or doing other things) because it's not computationally feasible (e.g. stating that the ontology is huge)
    * One way to see if this is a good idea is to test with the entities that are currently doing well within the 'nicely' negative-sampled set, and see what happens with those once the entire ontology becomes the database

**Evaluation:**

* Compare cross- and bi-encoders based on f1-score (which can be outlined in the Implementation chapter)
* Compare results from experiments on Faiss based on the ranking (e.g. with MRR) (which will be presented in the Results chapter)
* Evaluate Faiss results based on ranking immediately, as well as after re-ranking with the cross-encoder
* Analyse weird-seeming ranks and targets, to determine if something is wrong with the process or the equivalence encoded in the ontology

**Fine-tuning:**

* Finetune the bi-encoder first and then use that for the Faiss experiments
* Could also use Faiss results to inform negative sampling, which would require feeding that back into the bi-encoder
* A possible experiment/research question is to train one round with the current set-up, and then one more round where I use Faiss results as the negative samples, and see how that affects performance

**Submission details:**

* Dissertation should be about 32-40 pages, and a quarter of that (about 10 pages) could be Chapter 2
    * **Background:** what are ontologies/why should anyone care, what are subsumptions, how does BERT fit into this (history of BERT models not necessary, but how they fit into the problem), figures to explain things (e.g. two ontology-trees connecting, nodes with metadata included in them)
    * **Literature review:** how others have approached the problem
    * **Research questions:** informed by all of this, what am I going to examine
* Keep the other marker in mind, and that I need to explain the problem to them too
* Moving from notebooks to scripts is ideal but optional, it doesn't need to be prioritised, especially because the code is only ever looked at if something seems weird in the dissertation

### Next objectives

1. Finalise the research questions and exactly what I'm doing
2. Fine-tune the bi-encoder and see if the tokenizer/model can be stored offline for future tokenizations/embeddings
3. Consider pruning ontologies (e.g. the same as BERTSubs), and build dataset for the Faiss section
4. Plan all experiments that need to be done, and start running them if there's time
