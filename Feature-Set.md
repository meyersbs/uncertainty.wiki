### &#9658; Feature Set

The features used to train this implementation of the classifier were reverse-engineered from those provided in the [Szeged Uncertainty Corpus](https://github.com/meyersbs/uncertainty/wiki/Corpora). They are briefly described below with examples.

#### &#9733; Surface Form of Tokens

##### 1) Prefixes of Length 3-5

| Token            | ``Distinct``         |                       |                        |
|-----------------:|:---------------------|:----------------------|:-----------------------|
| <b>Features</b>  | ``Dis``              | ``Dist``              | ``Disti``              |
| <b>Formatted</b> | ``prefix_3_Dis:1.0`` | ``prefix_4_Dist:1.0`` | ``prefix_5_Disti:1.0`` |

&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L36-L74)

##### 2) Suffixes of Length 3-5

| Token            | ``Distinct``         |                       |                        |
|-----------------:|:---------------------|:----------------------|:-----------------------|
| <b>Features</b>  | ``nct``              | ``inct``              | ``tinct``              |
| <b>Formatted</b> | ``suffix_3_nct:1.0`` | ``suffix_4_inct:1.0`` | ``suffix_5_tinct:1.0`` |

&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L84-L122)

##### 3) Stems/Lemmas w/ a Window of Length 2

The stem/lemma of the two previous tokens, the current token, and the two following tokens.

| Substring             | ``Cells ``        | ``in``          | ``Regulating``       | ``Cellular``         | ``Immunity``      |
|----------------------:|:------------------|:----------------|:---------------------|:---------------------|:------------------|
| <b>Relative Index</b> | ``-2``            | ``-1``          | ``0``                | ``1``                | ``2``             |
| <b>Features</b>       | ``cell``          | ``in``          | ``regulate``         | ``cellular``         | ``immun``         |
| <b>Formatted</b>      | ``lemma_-2_cell`` | ``lemma_-1_in`` | ``lemma_0_regulate`` | ``lemma_1_cellular`` | ``lemma_2_immun`` |

&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L135-L153)

##### 4) Surface Patterns w/ a Window of Length 1

A string of characters representing the <em>surface-pattern</em> or <em>shape</em> of a word.
* ``A`` and ``a`` denote uppercase and lowercase character sequences, respectively.
* ``0`` denotes numerical sequences.
* ``G`` and ``g`` denote uppercase and lowercase Greek character sequences, respectively.
* ``R`` and ``r`` denote uppercase and lowercase Roman Numeral sequences, respectively.
* ``!`` denotes the presence of non-alphanumeric characters.

| Substring             | ``in``           | ``Regulating``   | ``Cellular``     |
|----------------------:|:-----------------|:-----------------|:-----------------|
| <b>Relative Index</b> | ``-1``           | ``0``            | ``1``            |
| <b>Features</b>       | ``a``            | ``Aa``           | ``Aa``           |
| <b>Formatted</b>      | ``pattern_-1_a`` | ``pattern_0_Aa`` | ``pattern_1_Aa`` |

&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L165-L217)

##### 5) Pattern Prefix

The first character in the surface pattern of the current token.<sup><b>[`[1]`](#f1)</b></sup>

| Substring             | ``Regulating``       |
|----------------------:|:---------------------|
| <b>Relative Index</b> | ``0``                |
| <b>Features</b>       | ``Aa``               |
| <b>Formatted</b>      | ``pattern_prefix_A`` |

&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L165-L217)

#### &#9733; Syntactic Properties of Tokens

##### 6) Part-of-Speech Tags w/ a Window of Length 2

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Substring: ``Cells`` (<em>NNS</em>) ``in`` (<em>IN</em>) ``Regulating`` (<em>VBG</em>) ``Cellular`` (<em>JJ</em>) ``Immunity`` (<em>NN</em>) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current Token: ``Regulating`` (<em>VBG</em>) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Features: ``NNS``, ``IN``, ``VBG``, ``JJ``, ``NN``<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formatted Features: ``pos_-2_NNS``, ``pos_-1_IN``, ``pos_0_VBG``, ``pos_1_JJ``, ``pos_2_NN``

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L229-L247)

##### 7) Syntactic Chunk w/ a Window of Length 2

The Chunk tags used in Vincze <em>et al.</em><sup><b>[`[1]`](#f1)</b></sup> were obtained using the C&C Chunker. Due to lack of availability, we used the <<CHUNKER>> from NLTK.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Substring: ``Cells`` (<em>I-np</em>) ``in`` (<em>B-pp</em>) ``Regulating`` (<em>B-vp</em>) ``Cellular`` (<em>B-np</em>) ``Immunity`` (<em>I-np</em>) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current Token: ``Regulating`` (<em>B-vp</em>) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Features: ``I-np``, ``B-pp``, ``B-vp``, ``B-np``, ``I-np``<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formatted Features: ``chunk_-2_I-np``, ``chunk_-1_B-pp``, ``chunk_0_B-vp``, ``chunk_1_B-np``, ``chunk_2_I-np``

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L267-L285)

##### 8-A) Stems/Lemmas w/ Current Chunk w/ a Window of Length 1<sup><b>[`[1]`](#f1)</b></sup>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Substring: ``Cells`` (<em>NNS/I-np</em>) ``in`` (<em>IN/B-pp</em>) ``Regulating`` (<em>VBG/B-vp</em>) ``Cellular`` (<em>JJ/B-np</em>) ``Immunity`` (<em>NN/I-np</em>) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current Token: ``Regulating`` (<em>VBG/B-vp</em>)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Features: ``B-vp in``, ``B-vp regul``, ``B-vp cellular``<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formatted Features: ``L_-1_in_C_0_O``, ``L_0_regulate_C_0_O``, ``L_1_cellular_C_0_O``

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L302-L321)

##### 8-B) Stems/Lemmas w/ Current POS w/ a Window of Length 1<sup><b>[`[1]`](#f1)</b></sup>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Substring: ``Cells`` (<em>NNS/I-np</em>) ``in`` (<em>IN/B-pp</em>) ``Regulating`` (<em>VBG/B-vp</em>) ``Cellular`` (<em>JJ/B-np</em>) ``Immunity`` (<em>NN/I-np</em>) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Current Token: ``Regulating`` (<em>VBG/B-vp</em>)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Features: ``VBG in``, ``VBG regul``, ``VBG cellular``<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formatted Features: ``L_-1_in_P_0_VBG``, ``L_0_regulate_P_0_VBG``, ``L_1_cellular_P_0_VBG``

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#128190; [Code](https://github.com/meyersbs/uncertainty/blob/development/uncertainty/features/features.py#L338-L357)

### &#9749; Footnotes

&#128195; <a name="f1">`[1]`</a> This feature is present in the reverse-engineered dataset, but is not described within Vincze <em>et al.</em><sup><b>[`[2]`](#f2)</b></sup>

&#128195; <a name="f2">`[2]`</a> [Vincze, V. (2015). Uncertainty detection in natural language texts (Doctoral dissertation, szte).](http://doktori.bibl.u-szeged.hu/2291/1/Vincze_Veronika_tezis.pdf)