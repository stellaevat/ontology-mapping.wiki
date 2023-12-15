**Date:** 29/11/2023 \
**Time:** 14:30-15:00 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Made progress with custom model, but results don't match the standard AutoModel

### Issues discussed

**Custom bi-encoder:**

* AutoModelForSequenceClassification source code might help
* No need to continue trying to re-implement standard model (except for own sanity)
* May need to rewrite training loop to incorporate two models/inputs - many tutorials available online
* Will need to include two sepaete models incrementally trained on each input, and classifying based on the (cosine) similarity of the embeddings from each

### Next objectives

1. Look up tutorials on rewriting the training loop 
2. Continue implementing custom model for bi-encoder
