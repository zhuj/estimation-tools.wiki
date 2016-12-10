# estimation-tools

![pp](https://github.com/zhuj/estimation-tools/raw/master/example/pp-super-panther.png "Super Pink - Stop")

**Warning**, the page is still under development. It has already contained a lot of info, but there are TODOs I'm going to fill.

***

Techniques and Tools which could help you to estimate a scope of work:

![this](https://github.com/zhuj/estimation-tools/raw/master/example/steps.png "Steps to achieve happiness") 

***

It converts a Mind Mapped project decomposition like [this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.xmind): ![this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.xmind.png "The MindMap decomposition screenshot") 
into an Xlsx estimation report like [this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.mm.f.xlsx "The report"): ![this](https://github.com/zhuj/estimation-tools/raw/master/example/Estimation%20Tool.mm.xlsx.png "The report screenshot")

## The Idea

The idea is to use Mind Mapping to make you project decomposed into parts: from stages down to simple tasks (see [Work breakdown structure](https://en.wikipedia.org/wiki/Work_breakdown_structure "Work breakdown structure") and [Three-point estimation](https://en.wikipedia.org/wiki/Three-point_estimation "Three-point estimation")). An introduction of a special node value format for extra elements (roles, estimation numbers and comments) will allow estimation tool to analyze the MindMap file and to create a report speadsheet with the decomposition and estimates.

## MindMap improvements

There is three _special nodes_ which are caught by the tool (matching the node value determines the its type). All other nodes (starting from the root up to a first _special node_) are _general nodes_ - it's just the project decomposition. For more details of the behavior see [How It Works section](#how-it-works).

#### Estimation node

An _estimation node_ specifies the value of resource range (minimum, realistic and maximum time) required for the node it's connected with. It could/should be connected either to _general node_ or to _role node_. Also it should always be a *single leaf node*: if a node has an _estimation node_ as a child, there should not be any other child nodes in the first one.

**Node value format**: `estimate=O/E/P` - the keyword `estimate` with an equal sign and a set of three numbers divided by a slash sign, where `O` (optimistic), `E` (expected) and `P` (pessimistic) are non-negative numbers (0 <= `O` <= `E` <= `P` < Infinity) - see [Three-point estimation](https://en.wikipedia.org/wiki/Three-point_estimation):

* `O` (optimistic) - the best-case estimate - value defines absolute minimum of required time of a resource;
* `E` (expected) - the most likely estimate - is an amount of resource time likely to be enough;
* `P` (pessimistic) -  the worst-case estimate - is a maximum resource time (think it like «this time is enough even if almost all goes wrong»).

It does not defined which time metric you should use (story points, days, hours, Friday evenings, ...) - only one rule you have to follow: *all* _estimation nodes_ should have one and the same metric through your MindMap.

#### Role node

A _role node_ is used to specify type of resource (role) required for the node it's connected with: it could be placed only between a _general node_ and its _estimation node_. In that case it's possible to specify several _roles_ (with their _estimations_) for a single _general node_.

**Node value format**: `(rolename)` - the role title enclosed in parentheses, where `rolename` is just a string without spaces identifies type of the resource or/and activity (i.e. coder, developer, analyst, admin, manager, ...).

#### Comment node

A _comment node_ is used to highlight/clarify additional information to the node it's connected with: it's always a leaf node and should be connected only to _general nodes_.

**Node value format**: `[prefix] text` - the node should have a multi-line text value, each line starts with a _prefix_ enclosed in brackets (i.e. `[idea] let's document the rules`).

According to the _prefix_ the following text will be changed and placed to the report by the rule defined for that prefix.

## Report Format

The result report is a spreadsheet (xlsx document). It's just a compact representation of the original MindMap with final numbers: it shows the original task decomposition with estimations and statistics over them. All original tree and decomposition goes from MindMap as it was, all calculations are injected to the report as a formulas: you always can change any data directly in the report (useful if someone wants to play with scope/numbers) and recalculate result directly in the report document (you don't have to modify the original MindMap and use the tool for each change).

The document has the header (captions for column), the body (rows for nodes in the MindMap with estimations) and footer (aggregation over the numbers from the body).

Main columns (used in the report body part) are the following:

1. *Title* - it contains names of _general nodes_ (hierarchy is shown with the magic of indention);
2. *Usage multiplier* - it shows if the row should be used in the report statistics (technical column, hidden);
3. *Comment* - aggregated comment from the _comment nodes_;
4. *Estimation* - three column for _O_ (optimistic, min), _E_ (expected, real) and _P_ (pessimistic, max) - original estimations from the MindMap;
5. *Weighted mean* - mean value, calculated by the formula `(O + 4*E + P) / 6`;
6. *Standard deviation* - the deviation of the estimation interval, formula: `(P - O) / 6`;
7. *Squared deviation* - squared value of the previous column (technical column, visible).

Footer has extra several rows with their own structure:

1. *Total row* - it summarizes by rows all estimation columns, weighted means, range sizes and squared range. It uses [SUMPRODUCT](https://support.office.com/en-us/article/SUMPRODUCT-function-16753e75-9f68-4874-94ac-4d2145a2fd2e) with _usage multiplier_ column value to filter rows;
2. *Total rows (for each role)* - there is a row for each role in the original MindMap, it summarizes values the same way (but for estimations marked by the appropriate role only);
3. *Standard deviation* for total project work - square root of the _Squared deviation_ from the _Total row_;
4. *Correction factor* - is used to make a correction based on the history of the estimator, default value is 1.5;
5. *Min (P=95%)* and *Max (P=95%)* - both calculated and corrected - total estimation of the project.

See [Three-point estimation](https://en.wikipedia.org/wiki/Three-point_estimation) for details (formulas and math).

## Estimation Approach

TODO: techniques description with samples

TODO: step-by-step tutorial (screenshots)

## How It Works

*Warning*: this section is a translation from python language to English.

TODO: input format (uppercase attributes), script arguments

TODO: strict node format

TODO: detailed script algorithm

TODO: don't forget to recalculate formulas (see [the known issue](http://xlsxwriter.readthedocs.io/bugs.html#formula-results-displaying-as-zero-in-non-excel-applications) and [implementation details](http://xlsxwriter.readthedocs.io/working_with_formulas.html#formula-results))

TODO: link to [xlsxwriter](http://xlsxwriter.readthedocs.io)

## How to Use

It loads MindMap ([freemind format](http://freemind.sourceforge.net/wiki/index.php/File_format)) file and transforms it to xlsx report:

    usage: estimate.py [-h] [options] [-o OUTPUT] filename

    Converts freemind estimation to xlsx report.

    positional arguments:
      filename       a freemind (mindmap) file to be converted

    optional arguments:
      -h, --help           show this help message and exit
      --sort, -s           sort children nodes by title
      --theme THEME        use a given .py file as a theme
      --p99                use P=99% instead of P=95%
      --no-roles           don't provide estimation details for each role
      --formulas           use formulas for estimation numbers
      --filter-visibility  don't hide multiplier/visibility column, use it as a filter instead (EXPERIMENTAL)
      -o OUTPUT            out file name


First, you have to export your MindMap to [freemind format](http://freemind.sourceforge.net/wiki/index.php/File_format).
Then, call the script with its name as an argument - the report will be produced next to the given file.

It's **important** to recalculate formulas in the result document (see [the known issue](http://xlsxwriter.readthedocs.io/bugs.html#formula-results-displaying-as-zero-in-non-excel-applications) and [implementation details](http://xlsxwriter.readthedocs.io/working_with_formulas.html#formula-results)) and (re)save it after. Hotkeys are the following ([source](https://support.office.com/en-us/article/Excel-keyboard-shortcuts-and-function-keys-1798d9d5-842a-42b8-9c99-9b7213f0040f)): 
* F9 - Calculate all worksheets in all open workbooks;
* Shift+F9 - Calculate the active worksheet;
* Ctrl+Alt+F9 - Calculate all worksheets in all open workbooks, regardless of whether they have changed since the last calculation;
* Ctrl+Alt+Shift+F9 - Check dependent formulas, and then calculate all cells in all open workbooks, including cells not marked as needing to be calculated.

## Recommended tools

* Xmind 8 - [free version](http://www.xmind.net/download) is enough, but it's Ok to use any other MindMap editor which exports [freemind format](http://freemind.sourceforge.net/wiki/index.php/File_format);

* Python 2.7 (+pip) - [download](https://www.python.org/downloads/) if it's required;

* xlsxwriter - install it with [pip](https://en.wikipedia.org/wiki/Pip_(package_manager)), see [module page](http://xlsxwriter.readthedocs.io/).

* yEd - just [download](http://www.yworks.com/products/yed) and use it:)