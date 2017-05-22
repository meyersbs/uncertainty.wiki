### &#9658; Classification

#### &#9733; Algorithms

Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> trained a Linear [Conditional Random Fields (CRF)](http://blog.echen.me/2012/01/03/introduction-to-conditional-random-fields/) model for detecting semantic uncertainty in English. The backbone of a Linear CRF is the principle of [Maximum Entropy](https://en.wikipedia.org/wiki/Principle_of_maximum_entropy), which is also the basis for our equivalent [Logistic Regression](http://faculty.cas.usf.edu/mbrannick/regression/Logistic.html) algorithm (from [scikit-learn](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)).

#### &#9733; Feature Set

The features used for training are explained in the aforementioned paper, and we have provided in-depth explanations and examples on our [Feature Set](https://github.com/meyersbs/uncertainty/wiki/Feature+Set) page. Features are word-based with sentence-level context taken into consideration. Each word will have between `13` (sentence length of `1`) and `28` (sentence length of `5` or more) features. Features are then aggregated to ensure equal numbers for every word. A feature can either be present in a word (denoted by `1.0`) or absent (`0.0`).

#### &#9733; Binary Classification

Our model supports the original binary classification from Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup>, where a label of `C` indicates `certainty` and a label of `U` indicates `uncertainty`. In the same manner as the original, a sentence is considered uncertain if any of the words within that sentence are uncertain. 

#### &#9733; Multilabel Classification

Our work extends the previous by breaking the `U` class into five distinct classes of <br>semantic</b> uncertainty:
* `E`: Epistemic - the proposition is possible (based on our knowledge of the universe), but its truth-value cannot be determined.
  * Ex: <em>It <b>may</b> be raining.</em>
* `D`: Doxastic - the proposition is assumed to be true or false, but its truth-value cannot be determined.
  * Ex: <em>He <b>believes</b> the Earth is flat.</em>
* `I`: Investigation - the proposition is in the process of having its truth-value determined.
  * Ex: <em>We <b>examined</b> the role of fire in the development of civilization.</em>
* `N`: Condition - the proposition is truth or false based on the truth-value of another proposition.
  * Ex: <em><b>If</b> it rains, we <b>will</b> stay inside.</em>

The fifth class, `U`, is a little different than the other four. Given a sentence, if there are two or more labels of `E`, `D`, `I`, or `N` present, the label with the maximum occurrences is assigned to the sentence. If multiple uncertainty classes have the same maximum occurrences, the sentence is labeled as generally uncertain, `U`.

### &#9749; Footnotes

&#128195; <a name="f1">`[1]`</a> [Vincze, V. (2015). Uncertainty detection in natural language texts (Doctoral dissertation, szte).](http://doktori.bibl.u-szeged.hu/2291/1/Vincze_Veronika_tezis.pdf)