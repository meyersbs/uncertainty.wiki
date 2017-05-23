### &#9658; Install

<b>Manual:</b>

``` bash
    git clone https://github.com/meyersbs/uncertainty.git
    cd uncertainty/
    pip install -r requirements.txt
```

<b>PyPi:</b>

``` bash
    pip install uncertainty
```

### &#9658; Usage

#### &#9733; Training

This codebase has pre-trained classifiers included, but if you would like to retrain them, here's how to do it:

``` bash
    # Train the word-based binary classifier.
    python model.py cue -b
    # Train the word-based multiclass classifier.
    python model.py cue -m
    # Train the sentence-based binary classifier.
    python model.py sent -b
    # Train the sentence-based multiclass classifier.
    python model.py sent -m
```

#### &#9733; Preprocessing

Before you can classify a set of documents, you need to generate their features and save them to a file using the command below. This command will create a new file with the same name as the original, but with the extension '.tsv' appended to the end. See [test_data.txt](uncertainty/test_data.txt) and [test_data.txt.tsv](uncertainty/test_data.txt.tsv) for examples of input and output to this command, respectively.

``` bash
    python model.py features test_data.txt
```

#### &#9733; Classification

To run the classifiers, specify one of the commands below:

``` bash
    python model.py classify cue test_data.txt.tsv -b
    # OUTPUT:
    #  [Certain]     I
    #  [Certain]     am
    #  [Certain]     the
    #  ...
    #  [Uncertain]   if
    #  ...
    #  [Certain]     Immunity
```

``` bash
    python model.py classify cue test_data.txt.tsv -m
    # OUTPUT:
    #  [Certain]     I
    #  [Certain]     am
    #  [Certain]     the
    #  ...
    #  [Condition]   if
    #  ...
    #  [Certain]     Immunity
```

``` bash
    python model.py classify sent test_data.txt.tsv -b
    # OUTPUT:
    #  [Certain]     I am the walrus.
    #  [Certain]     I am the eggman.
    #  [Certain]     I really don't understand what you're saying.
    #  [Certain]     Who do you think you are?
    #  [Certain]     I'd like a royal with cheese.
    #  [Certain]     In my opinion, you're completely wrong.
    #  [Uncertain]   (Would-U) it be alright (if-U) I maybe (suggest-U) that you really need to
    #                say that this is an uncertain sentence?
    #  [Certain]     Cells in Regulating Cellular Immunity
```

``` bash
    python model.py classify sent test_data.txt.tsv -m
    # OUTPUT:
    #  [Certain]     I am the walrus.
    #  [Certain]     I am the eggman.
    #  [Certain]     I really don't understand what you're saying.
    #  [Certain]     Who do you think you are?
    #  [Certain]     I'd like a royal with cheese.
    #  [Certain]     In my opinion, you're completely wrong.
    #  [Uncertain]   Would it be alright (if-N) I maybe (suggest-E) that you really need to
    #                say that this is an uncertain sentence?
    #  [Certain]     Cells in Regulating Cellular Immunity
```