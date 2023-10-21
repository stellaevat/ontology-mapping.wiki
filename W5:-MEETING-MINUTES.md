**Date:** 17/10/2023 \
**Time:** 15:00-15:30 \
**Present:** Dr Jake Lever, Stella Eva Tsiapali

### Progress made

1. Read some more papers
2. Looked into how to load OWL data and extract the relations encoded in it:
    * Write parsing script, or
    * Use OWLAPI in conjunction with JPype
3. Looked into the code of *Chen et al.*
4. Looked at the structure of specific ontologies, esp. in depth for Gene Ontology (GO):
    * Split into 3 (*cellular component*, *biological process*, and *molecular function*)
    * Different types of relations (*is_a*, *part_of*, *regulates*, *positively_regulates*, and *negatively_regulates*)
    * 3 parts are *is_a* disjoint, but have other relations between them
5. Came up with idea for how to analyse results:
    * Compare across types of GO relations
    * Compare within vs across 3 sections of GO
6. Started setting up, but struggling to enable CUDA for GPU

### Issues discussed

**Data & loading:**

* OBO files much better formatted than OWL
* Python may also have libraries to parse OBO, e.g. look into **pronto**
* JPype for OWLAPI would complicate things, so avoid it
* Consider using DOID and NCIT for cancer-related concepts, Jake already very familiar with DOID

**Ontology Alignment:**

* When considering a node to add to the ontology there are 3 possible outcomes:
    1. Already has a direct match in the ontology (and which is that)
    2. No match in the ontology but fits somewhere in it (and where is that)
    3. No match in the ontology and no good fit anywhere in it (only likely if aligning unrelated ontologies)
* Clustering can be used to break the ontology into sections, and then we can try to align only with some of those (e.g. based on closest centroids)
* Alternatively, can utilise intrinsic hierarchy of the ontology, and trace a path from the root to the best place for the new node (e.g. a multi-class classification at every step)
* Writing some basic things down in code can help guide decision on what methods to use

**Enabling CUDA:**

* Find and install the right drivers
* If issues persist, contact Jake with GPU name to look into it

### Next objectives

1. Load and parse data from DOID and NCIT
2. Start writing some basic things down in code
3. Continue literature surveying on the side