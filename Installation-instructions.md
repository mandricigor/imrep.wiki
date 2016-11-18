ImReP is written in ([Python 2.7](https://www.python.org/)) programming language. In order to properly use ImReP, first, download its source code from [https://github.com/mandricigor/imrep](https://github.com/mandricigor/imrep) to your server and make sure that the following dependencies are met:

* [Biopython](http://biopython.org/)
* [IntervalTree](https://pypi.python.org/pypi/intervaltree/2.0.4)
* [jellyfish](https://pypi.python.org/pypi/jellyfish)
* [NumPy](http://www.numpy.org/)
* [NetworkX](https://networkx.github.io/)
* [SuffixTree](http://www.daimi.au.dk/%7Emailund/suffix_tree.html)

In order to check that ImReP is installed properly, run 
    
    $ python imrep.py -h

from your command line. You should see the help message.