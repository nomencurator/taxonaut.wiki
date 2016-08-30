# Taxonaut: a comparative viewer of GBIF Species database
# Summary
Taxonaut is a Java application software navigating biological name usages and their hierarchies stored at GBIF using [GBIF Species API] (http://www.gbif.org/developer/species).  It provides a graphical way to compare multiple, i.e two or more, name hierarchies retrieved.  The result can be exported into an Excel format file.

# Licence
The software is distributed under [the Apache Licence](http://www.apache.org/licenses/LICENSE-2.0).
Excecutable jar file contains following third party softwares:  [GBIF API client Java code](https://github.com/gbif), [Apach axis](http://axis.apache.org/axis/) including [jaxrpc](http://axis.apache.org/axis/java/jaxrpc/), [Jackson version 1](https://github.com/codehaus/jackson), [Apache POI](https://poi.apache.org/), [Google guava](https://github.com/google/guava/wiki) and [Find Bugs](http://findbugs.sourceforge.net/).  These third party softwars are copyrighted by the original authors. All but Find Bugs are licenced under the Apache Licence.  Find Bugs is licensed under  [the Lesser GNU Public License](https://www.gnu.org/licenses/lgpl.html).

# Quick start
## How to run Taxonaut
[An executable jar file](https://github.com/nomencurator/taxonaut/releases/download/v3.1.3/Taxonaut-3.1.3-jar-with-dependencies.jar) of [current version](https://github.com/nomencurator/taxonaut/releases/download/v3.1.3/) is available.  Download the jar file and double click it, or if it does not work, execute java from the command line by typing
```
java -jar Taxonaut-3.1.3-jar-with-dependencies.jar
```
at the directory where the jar file is.  Java Runtime Environment is a available from [download site] (https://java.com/download/), if you do not have.  It is tested with Java version 8.  Network connection to GBIF data server (api.gbif.org) is essential.

## Operation
The software window has three panes of different purposes, Query pane, Result list pane and  Analysis pane.
![Screen components of Taxonaut](https://github.com/nomencurator/taxonaut/wiki/images/Lembus_w_popup_and_caption.png)
Size of there three panes are adjustable by dragging or clicking separators between panes.
Auxiliary pop-up is also shown to give additional information.
### Query pane
Query pane gives a text field to enter name or names to search.  It is case sensitive.  Names can be separated by `|` for `OR` search.  Rank of name usage can be specified by the Combobox under the name filed.  There are other options, checkboxes to include basionyms, synonyms or vernacular names, or, radio button to select a query mode from exact match, fuzzy match, suggested names (forward matching), search against full text, or name usages containing given name(s).  With vernacular name option, you can specify a language to search, or, English is assumes if unspecified, as GBIF Species API designed.  Pressing `Search` button, query against GBIF data starts.  Result of the query is shown as a list of name usages in Result list pane.  
### Result list pane
Result pane enables detailed examination of name usages and hierarchies where they are contained.  Click a column header to sort results.  Users can select name usage(s) of interest by mouse operation.  Selection of a single name usage causes hierarchy query against GBIF data source. Height and depth of hierarchy query can be specified by either number or rank depending on users' interest.  Result of query is shown in "Name Tree" tab of Analysis pane.  
Selection of multiple name usages enables the `Compare` button to compare.  Ways of multiple selection depend on systems; ctrl (or command in case of Mac) key + mouse button to select line by line or shift + mouse button to select in rage.  Comparison result is shown in "Hierarchies" tab in Analysis pane.  Once comparison finished, other selections can be added to the comparison by selection and pressing `Add` button.
### Analysis pane
Analysis pane has three tabs named as "NameTree", "Hierarchies" and "Detail".  Result of single selection of result pane is displayed in "Name Tree" tab as a hierarchy of the name usage, and in "Detail" tab for detail of the name usage selected.  Placing cursor on a name in name hierarchy pop-up showing detail not only of the selected name usages but also other name usages in the hierarchy.
The result of comparative analysis is shown as tables in tabs.
![Comparison of hierarchies]https://github.com/nomencurator/taxonaut/wiki/images/Lembus_comparison.png)
Column of tables represent hierarchies compared, with "Aligner" tree used to align tree displays of hierarchies shown on the top of tables.  Each cell of table contains name (or names, in some cases), which show higher name usages of the name in the "Aligner" column's cell.
### Export in Excel format
Selectiing "File" > "Export" from the menu bar on top of the window, a file selection dialog pops up.  Contents of Result list pane and Hierarchies tab in Analysis pane will be exported in separate sheets of single Excel file, either .xls or .xlsx format specified by file name extension or list of file types.
### Quit the software
The menu bar has "File" > "Exit" to terminate the software.

# Build from the source code
Java compiler is essential to build from the source code.  Use of [Apache Maven](https://maven.apache.org/) is strongly recommended.  To build, type
```
mvn complie
```
on the command line at the top directory of the source code.   To execute what comiled, type
```
mvn exec:java
```
or, to make executable jar file, type
```
mvn package````
