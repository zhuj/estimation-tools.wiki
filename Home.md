# estimation-tools

Techniques and Tools which could help you to estimate a scope of work.

It converts a Mind Mapped project decomposition like [this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.xmind): ![this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.xmind.png "The MindMap decomposition screenshot") 
into an Xlsx estimation report like [this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.mm.xlsx "The report"): ![this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.mm.xlsx.png "The report screenshot")

## The Idea

The idea is to use Mind Mapping to make you project decomposed into parts: from stages down to simple tasks (see [Work breakdown structure](https://en.wikipedia.org/wiki/Work_breakdown_structure "Work breakdown structure")). An introduction of a special node value format for extra elements (roles, estimation numbers and comments) will allow estimation tool to analyze the MindMap file and to create a report speadsheet with the decomposition and estimates.

## MindMap improvements

There is three _special nodes_ which are caught by the tool (matching the node value determines the its type). All other nodes (starting from the root up to a first _special node_) are _general nodes_ - it's just the project decomposition. For more details of the behavior see [How It Works section](#how-it-works).

##### Estimation node

An _estimation node_ specifies the value of resource range (minimum, realistic and maximum time) required for the node it's connected with. It could/should be connected either to _general node_ or to _role node_. Also it should always be a *single leaf node*: if a node has an _estimation node_ as a child, there should not be any other child nodes in the first one.

*Node value format*: `estimate=min/real/max` - the keyword `estimate` with equal sign and a set of three numbers splitted by the slash sign, where `min`, `real` and `max` are non-negative numbers (0 <= `min` <= `real` <= `max`).

* `min` value defines absolute minimum of required time of a resource;
* `real` is an amount of resource time likely to be enough;
* `max` is a maximum resource time (think it like «this time is enough even if almost all goes wrong»).

It does not defined which time metric you should use (days, hours, Friday evenings, ...) - only one rule you have to follow: *all* _estimation nodes_ should have one and the same metric through your MindMap.

##### Role node

A _role node_ is used to specify type of resource (role) required for the node it's connected with: it could be placed only between a _general node_ and its _estimation node_. In that case it's possible to specify several _roles_ (with their _estimations_) for a single _general node_.

*Node value format*: `(rolename)` - the role title enclosed in round brackets, where `rolename` is just a string without spaces identifies type of the resource or/and activity (i.e. coder, developer, analyst, admin, manager, ...).

##### Comment node

A _comment node_ is used to highlight/clarify additional information to the node it's connected with: it's always a leaf node and should be connected only to _general nodes_.

*Node value format*: `[prefix] text` - the node should have a multi-line text value, each line starts with a prefix closed in square brackets (i.e. `[idea] let's document the rules`).

According to the _prefix_ the following text will be changed and placed to the report by the rule defined for that prefix.

## Report Format

TODO: columns, math basis, meaning of the numbers
TODO: math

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

