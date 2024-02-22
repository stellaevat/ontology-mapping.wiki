**Date:** 21/2/2024 \
**Time:** 14:30-15:00 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Finalised features and negative sampling methods to test:
    * Features: (i) just term (ii) other info within term (iii) other info around term
    * Negative sampling: (i) one random (ii) several random (iii) several relatives
    * For the best combination potentially also compare with adding the higher results from Faiss back into it as negative examples
2. Produced datasets (tokenized sentences) for each of the 9 possible settings/combinations of the above
3. Wrote a preliminary abstract for the dissertation

### Issues discussed

**Pre-processing:**

* Does tokenizer change in the process?
    * No, so it's fine to tokenize everything from the beginning.
* Should I be stemming terms and/or removing stopwords from the definitions?
    * No, none of this required for BERT, all the data can be useful for learning connections.
* Should neighbour-style negative sampling be neighbours of the equivalent term or the subsumer? And should the equivalence itself be kept as one of the neighbours?
    * The subsumer neighbours make sense, and the equivalence might even be the hardest to guess against so it's good to keep it in (but no need to bother making sure that it's kept in for everything).

**Hyperparameter tuning:**

* For epoch number tuning, do I need to test with different epoch numbers or just use the max (e.g. 10) and compare the gradual results across them?
    * Can use just the max, and consider early stopping if the loss stops improving or even starts degrading. Keep saving parameters to return to them in the end. 
* Can I finetune on smaller sample than the training? In that case should it be fixed size or fixed ratio across settings?
    * Yes and either can work, it shouldn't make a big difference, it could make for a particularly boring research question.

**Testing/evaluation:**

* Currently planning to test all combos of features/negative samplng. If I can't make that time/resource-wise, could I do one then do the other on the best or simplest of those?
    * Yes, either, will likely prioritise as (1) all, (2) best, and (3) simplest.
* What to do with the cross-encoder? Keep training/fine-tuning to find best setting for that too to compare (bi-encoder and bi-cross combo) to? Or since doing really good from the beginning just compare with simplest setting for it (assuming none of my approaches will reach it anyway)? If doing every setting should I also tune or use the bi-encoder tuned parameters?
    * Could tune cross-encoder only for one of the settings and use those hyperparameters for all, or only produce a cross-encoder and compare to it for only one setting (e.g. the best bi-encoder version, though make sure it's not just the easiest one, maybe base it on the Fiass results instead of the immediate ones).
* Is k-fold cross-validation a must?
    * No.
* Confirm that the test sources for Faiss are just the test set portion and not everything (since training/validating are conducted on the rest)?
    * Yes, confirmed.

**Design suggestion:**

* Instead of cosine similarity try using the dot product for similarity (just as it is, without any additional linear/sigmoid layer.

### Next objectives

1. Start running the experiments (or fine-tuning first if doing that on a subset)
2. Work on the introduction/background sections of the dissertation 
