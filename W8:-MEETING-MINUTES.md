**Date:** 07/11/2023 \
**Time:** 15:00-15:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Resolved Hugging Face error by shortening input sentences (removing sibling entities)
2. Managed to run classifier and got poor results
3. Looked into cross-encoders and implemented accordingly (with combined source-target sentences)
4. Generated negative examples/subsumptions for training (for every true subsumption generate a false one to a random target)
5. Tried running with custom or default special tokens, but got similar results

### Issues discussed

**Tips for poor results:**

* Tune parameters (e.g. learning_rate, batch_size, epochs) to find sweet spot (e.g. learning_rate normally between 1e-3 and 1e-5)
* Output the loss function after each epoch, when debugging the model - training loss should go down in every epoch, otherwise something's wrong
* Try different pre-trained models
* Incorporating more information from source/target (e.g. descriptions, relatives) can help, but the basic (just names) version can still be used as a baseline to compare research questios with (e.g. effects of incorporating other info, using other pre-trained models, other entity markers)

**Negative sampling strategies:**

* Could pick target randomly, careful not to pick self/parent (as implemented now)
* Could pick source randomly too, instead of the ones involved in the positive examples
* In-batch contrastive learning: use batches of the data, scramble a batch and pick dissimilar examples from there
* Pick more challenging examples as the negative ones (e.g. ones that the system currently thinks are positive when they're not), similar to active learning
* Even representation between positives-negatives makes sense, but oversampling negatives could also be reasonable considering the context, consider it or try it out

**Bi-encoders explanation:**

* Requires custom model code - Jake will send some code on how this can be done
* Creates 2 distinct transformer models under the hood, one that becomes good at producing context vectors for source entities, and one for target entities (in practice it could be the same for both)
* Final layer takes input from both transformers and computes their similarity
* Output from final layer is used for the classification
* We can use it to compute vectors for all possible source/target nodes at once, and use fast methods for computing similarity, so that prediction can happen quickly
* Usually cross-encoder gives better performance but is less practical (takes longer to predict)

### Next objectives

1. Parameter tune to get better results, at least on the training set
2. Experiment with other methods for negative sampling
3. Experiment with adding more information to the input sentences
