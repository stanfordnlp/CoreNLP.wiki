## Basic compiling

Instructions below are from [basic-compiling.txt](http://nlp.stanford.edu/software/basic-compiling.txt):

To extract the code source files

    mkdir src
    cd src
    jar -xf ../stanford-corenlp-<version>-sources.jar 
    cd ..

The code would get extracted to the src directory

Recompiling the code base:

    ant
    cd classes ; jar -cfm ../stanford-corenlp-<version>.jar ../META-INF/MANIFEST.MF edu ; cd ..

For running ant, make sure you have ant installed and ANT_HOME set.

## In practice

It's possible to work directly from the git repository source. It's not very clear, but it's reasonably easy.

First, make sure you have Java 1.8 (`java -version`). And `ant` (`brew install ant`).

    git clone https://github.com/stanfordnlp/CoreNLP.git
    cd CoreNLP
    ant compile

That will take about a minute, but won't compile much. When you want to run a single file/class, ant will compile it at the same time, if needed.

Suppose you want to run the ClassifierExample in `CoreNLP/src/edu/stanford/nlp/classify/ClassifierExample.java`:

   ant compile run -Drun.class=edu.stanford.nlp.classify.ClassifierExample

Ant will recompile the file, if necessary, then run the `main()` method inside that class.