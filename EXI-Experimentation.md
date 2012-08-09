We ran some experiments with EXI compression.  

Config settings:
Default options are not going to help JSON at all because you're doing XML only compression, also you're keeping parts of the message that aren't useful in the context of atom -- like whitespace, and prefix names.

Try a setup with these options:
transmogrifier.setAlignmentType(AlignmentType.compress)
transmogrifier.setPreserveLexicalValues(false)
transmogrifier.setPreserveWhitespaces(false)


Here are the initial results.

Four Postgresql databases were created and each populated with 10 million rows.
* Database #1 XML + JSON data, EXI disabled
* Database #2 XML data, EXI disabled
* Database #3 XML + JSON data, EXI enabled
* Database #4 XML data, EXI enabled

**Fetch Results** (default 25 entries returned per page) with a category search enabled.  Results are in seconds.  Three tests were run against each database.
Database #1 - No EXI XML + JSON:  228.304  - 183.202 - 180.568
Database #2 - No EXI XML:  206.197 - 181.313 – 181.911
Database #3 - EXI XML + JSON:  196.008 - 180.588 - 178.764
Database #4 = EXI XML:  197.429 - 181.894 - 183.263

**Database sizes on disk.  Results in gigabytes.**
Database #1 - No EXI XML + JSON: 28
Database #2 - No EXI XML: 28
Database #3- EXI XML + JSON: 22
Database #4 - EXI XML: 18