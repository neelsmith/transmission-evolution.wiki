7/16/20 Project Notes

The original Spark LDA Notebook [Scholia Spark LDA](https://hub.gke.mybinder.org/user/neelsmith-summer2020nbs-xxsjq9a9/notebooks/scholia-spark-lda.ipynb): [![Binder](https://mybinder.org/badge_logo.svg)](https://hub.gke.mybinder.org/user/neelsmith-summer2020nbs-xxsjq9a9/notebooks/scholia-spark-lda.ipynb) created a topic model of the corpus of the Venetus A scholia. We wanted to refine this model to get a more accurate sense of the topic clusters inside the Venetus A. To accomplish this, we first prepared our data, working collaboratively to create a giant spreadsheet of topics.
Then, to create a more refined model, we focused on adjusting three individual parameters: Stopwords(done by Augusta), Number of Terms(done by Natalie), and Iterations(done by Anne-Catherine).
After updating the number of terms, and finding only a few differences, with a notable Apollo-Poseidon-Wall cluster, we decided to try a fewer number of iterations and refine our stopword list.
After more tests, we realized that we want more iterations and a smaller number of topics. Right now we have ten topics, but it seems like six or seven would be more accurate. Additionally, our analysis will be improved once we work more on the stopword list.
We then ran then 50 iterations for ten topics and repeated the 50 iterations through 9-6 topics.
100 iterations proved to be too many, as computer processing was inordinately slow.

Preliminary conclusions:
We want more than 50 but less than 100 iterations. 
Around six topics seems optimal.

Working Stop Words List: 
"de", "kai", "to", "thn", "gar", "twn", "h", "tou", "ws", "o", "ths", "ton", "dia", "mh", "ou", "pros", "eis", "men", "oi", "ouk", "en", "tous", "epi", "ta", "tw|", "tois", "auton", "ei", "nun", "peri", "hn", "oun", "autw|", "autou", "alla", "tas", "all'", "esti", "estin", "te", "th|", "touto", "tauta", "apo", "ek", "meta", "ti", "ec", "anti", "oude", "tines", "epei", "d'", "outws", "outw", "oux", "ke", "an", "ina", "ai", "ot", "out'", "upo", "auton", "mentoi", "tis", "pro", "ti", "ge", "t'", "to", "htoi", "tais", "osson", "oson", "ep'", "autw", "einai", "autar", "eite", "eisin", "toutwn", "authn", "auto", "allw", "allois", "autos", "he", "si", "th", "all", "min", "moi", "ote", "oud", "tw"

*Lemmatizing the article, elided particles/conjunctions, forms of to be + participles of to be, and pronouns/αυτος would be helpful*

Topic modelling attempts data: https://docs.google.com/spreadsheets/d/1tresc-ll7ZnEBc1LvTt8yOKv_r7jFRbkpCd1BbNH-Bw/edit?usp=sharing
