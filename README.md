# Computational Semantics Coursework, 2023/2024 academic year, spring

Assignments from a computational semantics course, 2023/2024 academic year, spring. Three homework notebooks and a literature review.

## Notebooks

**[hw1_wordnet_colexification_graph.ipynb](hw1_wordnet_colexification_graph.ipynb)**
Graph analysis of cross-linguistic verb semantics using WordNet. Extracts lemmas for a starting synset (`find.v.01`) across all available languages, builds a weighted colexification graph, and analyzes it with multiple centrality metrics and community detection algorithms (Girvan-Newman, Louvain). Includes comparison with the CLICS database.

**[hw2_verb_argument_clustering.ipynb](hw2_verb_argument_clustering.ipynb)**
Verb argument clustering using pre-trained Russian word2vec embeddings (NLPL model 220). Builds additive compositional representations for verb-noun pairs, then clusters them with hierarchical clustering (Ward linkage) and K-means. Analyzes cluster quality by finding the three nearest nouns to each centroid via cosine distance. Uses the verb "бить" (to beat) as the main dataset and "играть" (to play) as a reference.

**[hw3_commitment_semantics_nli.ipynb](hw3_commitment_semantics_nli.ipynb)**
Three-part assignment on commitment semantics and natural language inference. Part 1: analysis of commitment variation across operator types (modal, negation, conditional, question) in the English CommitmentBank, with a figure replicating Hofmann et al. 2023. Part 2: constructing Russian CommitmentBank stimuli with annotation and linguistic commentary. Part 3: converting CommitmentBank to an NLI dataset and training an MLP on BERT embeddings (bert-base-uncased with mean pooling).

## Literature Review

**[literature_review_marl_communication.pdf](literature_review_marl_communication.pdf)**
Review of five key papers on communication in multi-agent reinforcement learning: Zhu et al. 2022 (survey), Foerster et al. 2016 (RIAL/DIAL), Cao et al. 2018 (negotiation), Mordatch & Abbeel 2017 (emergent language), Lin et al. 2021 (autoencoder grounding).
