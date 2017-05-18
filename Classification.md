### &#9658; Classification

#### &#9733; Algorithms

Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> trained a Linear [Conditional Random Fields (CRF)](http://blog.echen.me/2012/01/03/introduction-to-conditional-random-fields/) model for detecting semantic uncertainty in English. The backbone of a Linear CRF is the principle of [Maximum Entropy](https://en.wikipedia.org/wiki/Principle_of_maximum_entropy), which is also the basis for our equivalent [Logistic Regression](http://faculty.cas.usf.edu/mbrannick/regression/Logistic.html) algorithm (from [scikit-learn](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)).

#### &#9733; Feature Set

The features used for training are explained in the aforementioned paper, and we have provided in-depth explanations and examples on our [Feature Set](https://github.com/meyersbs/uncertainty/wiki/Feature+Set) page. Features are word-based with sentence-level context taken into consideration. Each word will have between `13` (sentence length of `1`) and `28` (sentence length of `5` or more) features. Features are then aggregated to ensure equal numbers for every word. A feature can either be present in a word (denoted by `1.0`) or absent (`0.0`).

#### &#9733; Binary Classification

#### &#9733; Multilabel Classification

Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> trained their model using a Linear CRF (Maximum Entropy) algorithm; we used the equivalent Logistic Regression from scikit-learn. As described in the paper, the features are token-based, not sentence-based; the classifier attempts to classify tokens, and can then be applied to classify sentences as certain or uncertain by using the following heuristic: if a at least one token in the sentence is classified as uncertain, then the sentence may be regarded as uncertain.

In building the classifier, the independent variable is the human-annotated label of each token. The labels currently used are ``C`` used to denote a *certain* token and various ``U`` used to denote subcategories of *uncertain* tokens.

However, our implementation expands upon aspects of Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> that are not strictly captured by a binary classifier: semantic levels of uncertainty. The four overarching levels of semantic uncertainty discussed in Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> are Epistemic, Doxastic, Investigation, and Condition. We will not detail what they mean here (I really recommend reading that paper; it's excellent!), but we will note the labels used in the multiclass classifier: ``E`` for Epistemic, ``D`` for Doxastic, ``I`` for Investigation, and ``N`` for Condition.

We attempted to classify tokens and sentences based on the presence of uncertainty cues. Fortunately, Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> released an XML dataset containing each sentence and labeled cues, if any. Using the XML dataset and the previously described TSV dataset of pre-generated features, the algorithms in [this file](uncertainty/data/merge.py) compare the two datasets, matching sentences and outputting a new TSV file formatted in the same manner as the original, but with a sixth column (containing the multiclass label) inserted.

### &#9749; Footnotes

&#128195; <a name="f1">`[1]`</a> [Vincze, V. (2015). Uncertainty detection in natural language texts (Doctoral dissertation, szte).](http://doktori.bibl.u-szeged.hu/2291/1/Vincze_Veronika_tezis.pdf)