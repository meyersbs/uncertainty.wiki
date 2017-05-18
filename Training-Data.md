### Training Data

This classifier was trained using the human-annotated [Szeged Uncertainty Corpus](http://rgai.inf.u-szeged.hu/index.php?lang=en&page=uncertainty), which is composed of three sub-corpora:
* BioScape 2.0<sup><b>[`[1]`](#f1)</b></sup>
* FactBank 2.0<sup><b>[`[2]`](#f2)</b></sup>
* WikiWeasel 2.0<sup><b>[`[3]`](#f3)</b></sup>

The original corpus is provided in [XML](http://rgai.inf.u-szeged.hu/project/nlp/uncertainty/uncertainty.zip) and has been reformatted (by us) into [JSON](http://people.rc.rit.edu/~bsm9339/corpora/szeged_uncertainty/szeged_uncertainty_json.tar.gz) for readability.

A secondary <em>corpus</em> is provided within the [source code](http://rgai.inf.u-szeged.hu/project/nlp/uncertainty/clexperiments.zip) used in the experiments for the [ConLL-2010 Shared Task](http://rgai.inf.u-szeged.hu/index.php?lang=en&page=conll2010st). This <em>corpus</em> contains all of the pre-generated features used to train the original classifier. We have the unedited features available [here](http://people.rc.rit.edu/~bsm9339/corpora/szeged_uncertainty/merged_data.raw) and the updated features (with multiclass labels) available [here](http://people.rc.rit.edu/~bsm9339/corpora/szeged_uncertainty/merged_data).

### Footnotes

&#128195; <a name="f1">`[1]`</a> [Vincze, V., Szarvas, G., Farkas, R., Móra, G., & Csirik, J. (2008). The BioScope corpus: biomedical texts annotated for uncertainty, negation and their scopes. BMC bioinformatics, 9(11), S9.](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-9-S11-S9)

&#128195; <a name="f2">`[2]`</a> [Saurí, R., & Pustejovsky, J. (2009). FactBank: a corpus annotated with event factuality. Language resources and evaluation, 43(3), 227.](https://link.springer.com/article/10.1007/s10579-0$)

&#128195; <a name="f3">`[3]`</a> [Farkas, R., Vincze, V., Móra, G., Csirik, J., & Szarvas, G. (2010, July). The CoNLL-2010 shared task: learning to detect hedges and their scope in natural language text. In Proceedings of the Fourteenth Conference on Computational Natural Language Learning---Shared Task (pp. 1-12). Association for Computational Linguistics.](https://www.researchgate.net/profile/Domonkos_Tikk2/publication/2347862$)