
## Generic textual features

We will develop a pipeline to extract the feature set for characters, for classified tokens, and for lexemes for:

- longest common subsequence and shortest common supersequence
- Levenshtein edit distance
- n-gram similarity


## Corpus-specific material 

We will define and extract the following feature sets targetted specific at Iliadic manuscripts with *scholia*:

- morphological analysis and lemmatization of enough Greek text to support topic modelling.  (Due to the distribution described by Zipf's Law, this probably means parsing no more than 20% of the unique tokens.)
- topic modelling of scholia
- topic modelling of Iliadic text clustered by manuscript markings or paragraphoi
- social network analysis of Iliad text  clustered by paragraphoi, together with scholia commenting on those passages
- density of commentary across manuscripts on individual lines of the Iliad and on Iliadic text clustered by paragraphoi