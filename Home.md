# estimation-tools

Techniques and Tools which could help you to estimate a scope of work.

It converts a Mind Mapped project decomposition like [this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.xmind): ![this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.xmind.png "The MindMap decomposition screenshot") 
into an Xlsx estimation report like [this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.mm.xlsx "The report"): ![this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.mm.xlsx.png "The report screenshot")

## The Idea

The idea is to use Mind Mapping to make you project decomposed into parts: from stages down to simple tasks (see [Work breakdown structure](https://en.wikipedia.org/wiki/Work_breakdown_structure "Work breakdown structure")). An introduction of a special node format for leaf elements (roles, estimation numbers and comments) will allow estimation tool to analyze the MindMap file and to create a report speadsheet with the decomposition and estimates.

## MindMap improvements

TODO: leaf nodes semantics: roles, estimates and comments
TODO: links to "How It Works" section

## Report Format

TODO: columns, math basis, meaning of the numbers

## Estimation Approach

TODO: techniques description with samples
TODO: step-by-step tutorial (screenshots)

## How It Works

TODO: input format, script arguments
TODO: strict node format
TODO: detailed script algorithm
TODO: don't forget to recalculate formulas (link to the problem page)
TODO: link to xlsxwriter 

## Recommended tools

* Xmind 8 - [free version](http://www.xmind.net/download) is enough, but it's Ok to use any other MindMap editor which exports [freemind format](http://freemind.sourceforge.net/wiki/index.php/File_format);
* Python 2.7 (+pip) - [download](https://www.python.org/downloads/) if it's required;
* xlsxwriter - install it with [pip](https://en.wikipedia.org/wiki/Pip_(package_manager)), see [module page](http://xlsxwriter.readthedocs.io/).

