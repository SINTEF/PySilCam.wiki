It is useful to generate call graphs of the call graphs based on static analysis of the codebase. Below is an example of the function calls when using `silcam process` (master on 09/04/20):

![](https://raw.githubusercontent.com/wiki/SINTEF/PySilCam/images/call_graph_example.png)

This can be achieved with the Pyan package.

Install Pyan with:

`pip install git+https://github.com/ttylec/pyan`

You also need Graphviz installed

`sudo apt install graphviz`

Generate a call tree of the process module (png image) with the command:

`pyan pysilcam/process.py --dot --colored --no-defines --grouped | dot -Gnewrank=false -Tpng -Granksep=2 -o process.png`

Pyan only considers calls to function in the code files that you specify. So you can either give it all files in a folder (*.py), or specific files, like so:

`pyan pysilcam/{__main__.py,process.py,background.py,silcam_classify.py} --dot --colored --no-defines --grouped | dot -Gnewrank=false -Tpng -Granksep=2 -o multiple_files.png`