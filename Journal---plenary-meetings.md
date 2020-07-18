## Plenary group meetings


During the week of July 20-24, all RAs will meet individually with Profs. Ober and Smith.

---

### Friday, July 17

Reviewed optimized values of topic model parameters, and outline plans for refining models next week.

- use a value of 6-8 for `k`, but experiment once next week with insanely high value to see if that teases out any subtopics
- for regular experimentation use a value of 50 for iterations.  At the end of July, we will do at least one run with twice that number of iterations



### Wednesday, July 15

Reviewed initial work optimizing values of parameters for topic modelling of *scholia*.  Set goal of Friday for writing up determination of initial values for stop word list, number of iterations and value of `k`, the number of topics to find.


### Monday, July 13

Met briefly to evaluate progress and revise short-term goals.  East-coast editing team will focus on filling in lacunae in edition of *Iliad* 10 in the HMT archive;  West-coast team will continue work on *Iliad* 23.  We will concentrate for the rest of July on expanding coverage as widely as possible in the Twins:  since these manuscripts differ most from the multiple documents in the Venetus A, this will givest the broadest range of material to topic model in order to trace the transmission of scholiastic material in different manuscripts.

Noted light modification to standards for character encoding to include newly defined punctuation ("double grave" or "second grave accent") recognized in Venetus B and Upsilon 1.1.


---


### Thursday, July 9

Entire team presented summer work to ca. 20 international participants in  HMT Summer Experience.


### Monday, July 6

We met as a plenary group to generate evolutionary (bifurcating) trees from aligned results of analyzing horizontal variation in four versions of *Iliad* 9.


---

### Thursday, July 2


We met as a plenary group to review the traditional concept of "horizontal variation" in oral poetry, and discussed different possible metrics for computationally assessing horizontal variation in a systematic way. We looked in some detail at the Levensthein metric for edit distance and how that could be used to measure horizontal variation.  We plan to proceed first with edit distance at the character level for four versions of *Iliad*, book 9, available from the Homer Multitext project.  Subsequently, we hope to use edit distance as a similarity measure on tokens, and compute a measure of horizontal variation on individual tokens ("words") rather than characters.  We deferred considering whether n-gram metrics would be appropriate or helpful.

We then set aside time our mid-summer evaluation.  Professors Ober and Smith submitted a written report on this discussion, and will follow it up with further individual meetings with each of the five RAs.

---

### Weeks of June 29-July 3 and July 6-10

During these two weeks, we will not have plenary meetings at noon, eastern. Instead, editing small-groups will work independently for 20 hours, while helping lead the Homer Multitext project's 2020 Online Summer Experience every day from noon to ca. 1:30 eastern time.

These notes, therefore, will only annotate plenary meetings we held in the later afternoon, and will summarize the work of editing teams.


---


### Friday

We looked at more advanced applications of maximum likelihood methods, including how they can be used to model chronological development.  We made concrete plans for applying stemmatic algorithms to textual data next week.  Meanwhile, we noted that editorial teams continue to develop new material, and by setting up our analyses carefully now, we can easily update our input data, and regenerate our analyses.

Next week, we will not meet as a plenary group at noon eastern.  See following note.


### Thursday

Prof. Ober introduced the maximum likelihood method for reconstructing biological trees. Maximum likelihood selects the hypothesis which makes the observed data most likely:  it is not necessarily the historically true evolutionary tree.


The first step is to define a model.  We define a process of change, a reconstructed tree, find the branch lengths whith yield highest probably of generating observed data.

Likelihood is a conditional probability `P(D|M)` (the probability of observed data `D` given a model `M`).


We looked at simple probability examples with coin tosses.  If we observe in 100 tosses 21 heads and 79 tails, what is the likelihood of a model that the coin is a fair coin?  What is the likelihood of an alternate model?

If we look at a sequence of genetic characters, the probablity of a sequence is the product of their individual probabilities.

We can take the individual character's probability from their observed frequency.  The probability of a character `G` is 0.1;  and of `A`, 0.4.
These are called parameter values.


    πg = 0.1
    πa = 0.4

We can consider this a model.

Since the probability of the sequence `GA` is the product of these probabilities:

Likelihood = Prob(D|M) = 0.1 * 0.4 = 0.04


We then worked through example of how to rate an entire data matrix in terms of nucleotide frequencies.





### Wednesday, June 24

All five RAs presented a progress report to two visiting alumni of the Weiss Summer Research program (Stephanie Lindeborg and Brian Clark).



### Tuesday, June 23

Prof. Ober introduced the parsimony method for reconstructing biological trees. We discussed similarites between principles of parsimony in biological taxonomy and tradition stemmatic textual critical editing.

---

### Friday, June 19

We reviewed discussion over the past two weeks about data and how we develop higher-order *features* from data.

In generalizing about genetic data, we noted that we have looked at a number of hierarchically successive tiers of feature extraction:

- nucleotide characters
- codons
- amino acids
- more...

Computationally, developing these features involves clustering a fundamental sequence of data (nucleotide characters) at different hierarching levels (although we have also seen how appeal to external information can introduce non-linear or non-hierarchical structures).  But broadly speaking, many of the higher-order features can be directly aligned with underlying nucleotide character sequences.

We discussed analogies with analyzing textual data, and reviewed these classic tiered features in natural language processing  (arenthese

- characters [~ digital codepoints]
- **classified tokens**
- **lemmatized ["stemmed"] tokens**
- canonically citable units

(Emphasized items are ones we will begin to explore in more detail on Monday.)

As with the genetic analyses, each hierachical tier can be aligned with elements of the lower tier: our citable units are logical units guaranteed not to break lexical items ("words").  (We briefly compared the traditioanl use of canonical citation in Classics with other fields such as Biblical studies and law.)
But we noted that we often want to develop features that do *not* align with citation units, such as syntactic units in the Homeric poems (enjambement).  We discussed why tokens are a better choice for aligning features within citation units than characters.

We also considered how we might think about features to analyze manuscripts as physical artifacts.  These present more challenging problems.  Physical pages group content in tidy sequences, but may group multiple texts, and relations among the texts (such as *scholia* commenting on *Iliad* passages) may be as important as the content of the texts.  They also include numerous non-textual features, such as the ὑφ‘ ἕν, the dingbat scholion markers and the *paragraphos* mark.

RAs brought forward examples from their editing work this week, and we discussed at length the design of the Burney 86 manuscript, and how we can encode it to support this kind of analysis.  Our discussion included a brief introduce to "Churik's Law".




### Thursday, June 18

We introduced the concepts of "vertical" and "horizontal" difference in Homeric scholarship, what is meant by "plus" and "minus" verses in the *Iliad*, and discussed how these observations relate to performance traditions as they are reflected in our written texts.

We collectively worked  through
[this Jupyter notebook](https://mybinder.org/v2/gh/neelsmith/summer2020nbs/master?filepath=vertical-variation.ipynb) to translate those ideas into a concrete computational assessment of vertical variation between the Venetus A manuscript and the widely used critical edition by T.W. Allen.

In the course of this, we learned how to apply some crucial external code libraries for working with URN citation, and for working with citable text corpora.  Before we adjourned we successively computed vertical variation for the 15683 lines of Allen's edition vs. the 15640 lines of the Venetus A manuscript.

### Wednesday, June 17

We began with a technical examination of the Unicode standard for character encoding.  We noted the limits of ASCII, and the clear principles of the original Unicode project not only to define every character used in every known writing system, but to identify and encode them semantically, rather than by the varying form of glyphs used to represent a character.  We saw how major compromises in the name of practicality have introduced problems for digital text processing that we need to take account of.

The first problematic decision was the original choice to limit Unicode to 16-bit encodings (and thus to just over 65,000 possible characters).  Within just a few years, this limit had been reached, but not before 16 bits became a hard-code limit in many environments (such as Microsoft's operating systems, and the Java programming language). Today's Unicode standard incorporates more than 100,000 characters (with new emojis being proposed regularly), but to work with the full range of these *code points* in a programming language is always more complex than using the smaller set of the original Unicode or ASCII ranges.

The second problem arises from the compromise of "canonical equivalence" in Unicode. Much of the motivation for this design decision was probably in direct conflict with the Unicode goal of avoiding encoding presentational appearance: in writing systems such as ancient Greek, or many modern European languages, Unicode defines a sequence of, say, a letter + an accent as equivalent to a separate, single code point representing the combination of letter + accent.  This is easier for high-quality typesetting, but again complicates our work in processing texts in Unicode.  

Given these constraints, we looked at how you can incorporate external code libraries for specialized functions in Scala.  To summarize some key points:

- *repositories* are sources for automated identification and downloading of packages
- *packages* are pre-compiled binaries
- Scala uses the `import` keyword to make the classes of a particular package available to your code

Repositories have to be configured so your environment can find them.  Jupyter notebooks (using the almond kernel) use a different syntax than `sbt`.  We compared equivalent statements to configure a repository in each.

Packages have to be specified with a particular version, and again Jupyter notebooks and sbt have different syntaxes to express the same idea.

The Scala `import` keyword is generic: when your code recognizes a package reference with `import` it is identical in any environment.



### Tuesday, June 16

We introduced the concepts of homology and analogy in genetic analysis.  Prof. Ober introduced a famous example from *On the Origin of Species* comparing the hand of a human, the flipper of a dolphin, and the wing of bat.  Each appendage has 5 digits, and the same basic bone structure.  Our principle of parsimony leads us to interpret this as evolution from a shared common ancestor (rather than proposing multiple parallel instances of evolution). This kind of "descent with modification" is what we mean by *homology*.  Prof. Ober noted that parsimony assumes changes in evolution are infrequent, but this makes them important when we observe them.

A contrasting comparison could look at the wings of beetles, flies, birds and bats.  They have similar function, but despite this functional similarity that are different structurally.  We interpret these as examples of independent evolution:  evolution leading to a similar solution to the function of flight.  This is *analogy*.


When we want to think about character sequences in relation to structure and function, we may consider position of the sequence. In looking at genetic data for beetles, we can ask if the same genes make the same structure, and is the  structure in the same position in relation to other features


An evolutionary tree is one way to distinguish between homology and analogy in evolution, but requires assumptions.  We will look more closely next week when we construct evolutionary trees.  We stressed the importance of being explicity about assumptions.

We discussed alignment of genetic sequences and analogies with aligning different versions of texts.

Alignments are *homology statements*, interpretive statements that attempt to explain patterns in sequences of  genetic data.  We noted that due to insertions/deletions of genes, we may not always observe the same number of character states, and our alignment has to account for this.

Luke and Sophia briefly presented short abstracts we had previously looked at raising questions they want to explore.

### Monday, June 15

We introduced the Homer Multitext project's distinctive program of validation and verification.

*Validation* is an automated machine process (e.g., a spell checker that determines if a word occurs in a dictionary).  *Verification* is a computer-assisted human judgment.  It is more reliable than proof reading, which admirably fulfills the definition of madness as repeating the same act and expecting to get different results.

We looked concretely at using Docker to run virtual environments, and did some real-time trouble shooting to get Docker running on everyone's individual machines.  We are using [this Docker container](https://github.com/homermultitext/hmt-editor-container) for validation and verification.


---


### Friday, June 12

We looked at two useful Scala methods, the String class' `split` method and the Vector class' `mkString` method.  We noted that, like the String class' `replaceFirst` and `replaceAll` methods, the String parameter to `split` is actually a regular expression!  As a group, we each used the "counting nucleotides" notebook from [this repository on mybinder](https://mybinder.org/v2/gh/neelsmith/summer2020nbs/master) to load a matrix of character data for nearly 3,000 species of beetles.  We merged the rows into a single massive String with `mkString`, and then split the String into a long Vector of individual characters with `split`.

At that point, editing teams went into breakout rooms to answer two questions:

- what is the most frequent character?
- are the data Zipfian?

Both teams not only completed the assignment successfully, but went further.  When we regrouped in plenary session, we discussed what missing data mean, how to analyze the data while omitting missing values, and how to visualize the results with bar graphs.

Prof. Ober compared this data set from mitochondrial DNA with data from nuclear DNA, which show a much more even distribution.

We briefly introduced what is meant by a "Null hypothesis," and the idea of statistical measurements to assess the likelihood that an observed distribution is due to chance.


### Thursday, June 11

We reviewed the basic syntax of XML:  


- composed of *elements* named within `<>`
- elements can be qualified with *attributes* in form `name="value"`
- composition is **hierarchical** (so *chiasmus* is ok, but *synchysis* is not!)

We systematically surveyed the syntax and semantics of the subset of TEI XML markup allowed in the Homer Multitext project.  For the HMT project, XML markup falls in 4 tiers:


1. *transcription level* (or, editorial status): unclear, gaps, etc
2. *tokenization level*: words, abbreviations, superlinear addtions, deletions, corrections, scribal multiforms, character strings
3. *editorial disambiguation level*: named entities
4. *discourse disambiguation*: quotations and citable references



The main TEI elements allowed at each level are the following.

**Transcription level**

- `unclear`
- `gap`

**Tokenization level**


- `w`
- `num`
- `abbr/expan` choice
- `del` deleted by scribe (e.g., underdots)
- `add` text added (eg, above line)
- `orig/reg` choice: alternate reading offered (multiform)
- `sic/corr` choice: scribal correction

**Editorial disambiguation level**

Named entities with `@n` attribute with URN value:

- `persName`
- `placeName`
- `rs` with `@type` attribute


**Discourse level**


- `q` alone:  
    - quotation, work not extant
    - quoted example of language. Test: you would not  translate this when reading the text, e.g. explaining the declension of a noun by using another common Greek word as an example
- `cit` containing `q` and `ref`: quotation of extant work
- `title` with either CTS URN (extant work) or CITE2URN
- `rs` with `type="waw"` quoted expression not parseable as  a Greek word, e.g. "the letter σ"





### Wednesday, June 10

From our [wiki page for Scala](https://github.com/neelsmith/transmission-evolution/wiki/Scala), we worked through notebook 5, "Clustering and counting data with `groupby`." We took a complete diplomatic text of the *Iliad* and the text of nearly 10,000 *scholia* from the Venetus A and created histograms for each.  Although each corpus is not trivially small (more than 100K words in the *scholia*) and the word distribution of each corpus follows Zipf's Law, they show significant difference in the top vocabulary items: taking the top 20% suggested by the Pareto distribution's 80/20 rule we get notably different vocabulary lists.

This underscores points we discussed earlier in the week: every unique corpus has, to a greater or lesser degree, its own unique language, and strikingly so in the case of the Homeric poems originating a unique oral language.

### Tuesday, June 9

Briefly reviewed management of repositories with git.

Today's plenary session introduced Jupyter notebooks running a Scala kernel.  Using our [wiki page for Scala](https://github.com/neelsmith/transmission-evolution/wiki/Scala), we reviewed section 1, "Named expressions", and worked through notebooks 1-4 in section 2, "Collections of Data".

We focused on the use of `filter` and `map` methods to query and transform (respectively) a collection of data of any type.  We loaded data from the compilation of metrical summaries in the Venetus B and Upsilon 1.1 manuscripts that Luke and Augusta compiled, and generated summaries to show that the archetype lacked summaries of several books, and later readers added different solutions in the two manuscripts.


We looked at the [summary of Aristarchus' critical signs](http://www.homermultitext.org/ict2/?urn=urn:cite2:citebl:harley5693imgs.v1:f002r) in Harley 5693, and again used Jupyter notebooks to draw in a large Homer Multitext project data set counting thousands of occurences of critical signs in the Venetus A.

We were saddened to learn that Prof. Ober does not know why the beetle species `Hephaestion` shares a name with the Alexandrian grammarian and author of a lipogrammatic *Odyssey*, a chapter of  whose work "On critical signs" is preserved in two manuscripts.


### Monday, June 8

In discussing Zipf's Law, we noted the following points:

- in relation to language, Zipf's Law is a corpus-linguistic rule.  We should *not* equate any particular corpus with a *language*.
- when we study historical language like Latin and classical Greek, we are studying what Chomskian linguistics refers to as *performance*.  We cannot study what Chomsky calls *linguistic competence*, which is the judgment of a native speaker.
- all historical language study is therefore a corpus-linguistic study.  Notions like "Greek" and "Latin" are only meaningful in relation to particular corpora (even if the corpus happens to be "all the Greek known to exist")
- different corpora composed in the same language will have different word frequencies.  If they are large enough, they will obey Zipf's Law, but the specific frequencies of specific terms will vary from corpus to corpus.
- (Optionally, feel free to "attend" Prof. Smith's talk on this topic at this summer's virtual CANE conference.)


How large does a corpus need to be to show Zipf's distribution?  We looked at the frequency of words in Bancroft's text of the Gettysburg Address (only 272 words).  It approximates a flattened Zipfian pattern, but the most frequent terms only partially overlap the most frequent terms in large corpora of English.  We discussed what the terms suggest about

- syntax/style:  *that* is the most frequent term.  Lincoln's syntax in the Gettysburg is far more frequently subordinated than an average text in English.
- content: *we* is the third most frequent term.  Lincoln emphasizes the community of actors in the nominative case.

We then introduced the series of Jupyter notebooks that we will use this week to become familiar with basic scripting.



---

### Friday, June 5

We worked through the assigned phylogenetic analysis exercise.  Some key points:  

- parsimony is one model for evaluating a phylogenetic tree. It may or may not reflect true historical evolution.  There are other possible models.  (We will look at maximum likelihood later.)
- selection of features to analyze is a crucial phase of the analysis.  Domain expertise should lead to better selection of features.  When we're uncertain about the resulting tree model, increasing data can lead to more confidence in its internal consistency.

We briefly looked at a special kind of feature: DNA sequencing.  We could analyze this at different levels:

- nucleotide base AGCT
- codon (three nucleotides)
- gene

These are not independent, so we need to be careful in using analyses of the same material at different levels.

We compared genetic sequences to traditional text critical analysis.  Texts can be analyzed at different levels:

-  character ("letter")
-  token ("word" in its surface form)
-  lemmatized token
-  larger syntactic unit (such as Parry/Lord *formula* in Homeric poetry)

Like gene sequences, textual tokens are ordered.

This afternoon, we will meet in analysis groups, rather than editing groups.

### Thursday, June 4

- reviewed making bifolio images
- reviewed and updated assignments list on this wiki
- heard from Luke and Augusta about compilation of book beginnings in the "Twins".  Interestingly parallel lacunae in metrical summaries suggest that the both Venetus B and Upsilon 1.1 are closely following an archetype that had metrical summaries for some but not all books.  Addition of missing summaries in some cases indicate that readers had access to other sources for those summaries, and expected them or wanted to add them where missing.
- heard from Natalie, Sophia and Anne-Catherine about their discovery of apparent quire marks in Burney 86.  First examples they have found suggest that the MS is regularly organized in quaternions (that is, gathers of four bifolios == 8 folios, each recto and verso, so == 16 pages as numbered in modern books).  The fact that book 23 begins with quire 16 suggests that the original manuscript was actually bound in two codices.
- reviewed advantages of plain-text formats, and discussed formats we will use:
    - delimited-text for tabular models (or data matrices)
    - XML for text editions (to be discussed on Monday)
    - markdown for prose

Follow up and further links:

- note addition of links on "resources" page including videos to review `bash` and `git` and "How to learn markdown in 60 seconds"
- for Friday, editorial teams will push delimited-text files with their new data compilations to this repository

### Wednesay, June 3

*Notes*: we reviewed some basic ideas of phylogenetics. Analogies between biology and textual reconstruction: both construct trees (or *stemmata*) that model change through time; in both cases, evolution leads mostly to more diversity (of species, of versions of texts).  We construct trees by identifying *features* to compare, and use the principle of parsimony to organize the branchings in the tree to minimize the evolutionary steps required to explain the observed features.  Features can be of different kinds: presence/absence (Boolean), qualitative (large/medium/small), quantitative measures (number of arms).  We will manually construct trees for a couple of small data sets for Friday.  As we begin to edit our Greek texts, we will consider what kinds of information we record could be used to provide features for modelling transmission of the manuscript material.


### Tuesday, June 2

*Notes from initial comparison of MSS* and previous editions of *scholia*: Dindorf/Maas and Erbse are creating *critical* editions (reconstructions); we want to compare *diplomatic* editions (what's actually there).  We can compare text contents of *scholia* or *Iliad* but also other things we record: other texts (metrical summaries of the *Iliad*, titles), and punctuation practice; scribal metadata like Aristarchus' critical signs, *paragraphos* marks chunking the *Iliad* text in logical units; content distinguished by script (e.g., use of semi-uncial for marking *lemmata* in the Venetus A); system of linkages between *scholia* and *Iliad* (placement of numbers or dingbats on text and notes).

### Monday, June 1

- initial small groups for editing: Luke and Augusta will work on Upsilon 1.1 and Venetus B; Anne-Catherine, Natalie and Sophia will work on Burney 86 and Venetus A
- initial small groups for analysis: Luke and Sophia; Natalie, Augusta and Anne-Catherine
- reviewed prior publications of *scholia* by Erbse and Dindorf/Maas
