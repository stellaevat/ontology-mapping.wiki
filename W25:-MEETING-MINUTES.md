**Date:** 6/3/2024 \
**Time:** 13:00-13:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Hyperparameter tuned bi-encoder on all settings (but dropped "internal features" setting)
2. Wrote motivation section for dissertation
3. Wrote a preliminary dissertation structure for review

### Issues discussed

**Experiments:**

* Should I use an exhaustive or non-exhaustive Faiss index?
    * Keep exhaustive unless too expensive, in which case I can justify using non-exhaustive one (comparing the two could be a research question for another time)
* How to present hyperparameter tuning and early stopping for epochs?
    * Normally just stated and people take your word for it, if grasping for results to present then I can include graphs etc.
* Can I call what I'm doing with the input features "feature engineering" or is that something else? Maybe "feature selection"?
    * "Feature engineering" sounds right, not "feature selection" because it means something else
* Is it okay not to explicitly compare bi-encoder with cross-encoder, so that I don't need to also fine-tune 6 cross-encoders?
    * Yes, don't worry about it, bi-encoders generally assumed to be better anyway

**Dissertation:**

* Is it okay to use older sources when explaining more basic things/older concepts, e.g. ontologies?
    * Don't worry about sources being old, and also no need to cite very basic wide-spread concepts like ontologies (but maybe review articles would be good for that)
* **Ontology Alignment** section can talk about the task in general, then Previous Work section can talk about all sorts of approaches (including the deep learning ones)
* If not explicitly comparing bi-encoder with cross-encoder, then no need to explain the latter in the background section. Focus on bi-encoders and maybe also their importance in Information Retrieval
* **Sentence Generation** can also be called **Serialization** (turning tables of data into text strings)
* **Neural Network Architectures** can change into **Bi-encoder Implementation** if only focusing on that
* For the **Results**, if research questions are short enough they can be used as the section headings (e.g. "**RQ1: ...**")
* **Results** can conclude with some **Discussion** (of things not already covered) and/or **Error Analysis**
* **Reflection** in **Conclusion** should be about what you would do differently if you did this research again (no point in saying that you've learnt a lot etc.)


### Next objectives

1. WRITE
2. Produce embeddings for each setting and run Faiss
