**Date:** 31/10/2023 \
**Time:** 12:30-13:00 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Went through Colab on Hugging Face tokenization tricks
2. Wrote code for converting entities to sentences based on their source or target context
3. Implemented as end-to-end Hugging Face classification task - currently throws error

### Issues discussed

**Hugging Face error:**

* Thrown when training, some vector sizes don't match, seems to be related to embeddings
* Entity sentences likely too long, so remove siblings to reduce length
* Regarding tokenization, keep splitting at dashes

**How to address the problem:**

* Classification task:
    * Interesting idea, but doesn't take advantage of the target context at all
    * Most target entities won't show up in training so it won't be possible to predict them as supersumers
    * For multiple parents, it would need to be a multi-label classification
    * Check how much of the input is multi-parent - are there many with a few parents or few with many parents?
* Cross-encoder:
    * Input combining source and target context (e.g. source entity, its parents, target supersumer, data related to that)
    * Binary output of whether sentence represents a subsumption ot not
    * Requires producing negative examples for training
* Bi-encoder:
   * Also known as 'two tower' or 'late-interaction' model
   * Produce embedding separately for source and target entities, then compare embeddings for similarity (e.g. cosine similarity)
   * Embeddings can be pre-computer to help with efficiency, and there are fast ways to compute the cosine similarity

**Hugging Face AutoModels:**

* Normally all multiclass classifiers, with parameter __num_labels__ to indicate possible number of labels out (e.g. for binary classification still use these with 2 labels)
* AutoModelForSequenceClassification: To performs classification for entire sequence based on the [CLS] embedding
* AutoModelForTokenClassification: Spits out one embedding for each token (e.g. for PoS tagging)
* To use the embedding of a different token (e.g. entity marker as in _Soares et al., 2019_) need to implement custom model, can be straightforward to do

**Managing ideas:**

* Keep a diary of any ideas I come up with (e.g. the custom model for using embeddings from other sequence tokens)
* Can slowly narrow them down, and explore some in the end if I have time

### Next objectives

1. Resolve Hugging Face error by shortening sentences
2. Check how much of the dataset is multi-parent
3. Research cross-encoders & bi-encoders
4. Try the cross-encoder/bi-encoder approach