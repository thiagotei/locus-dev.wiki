## Locus/ICE detailed description

### Locus programming language

[Locus Optimization File Syntax and Semantics](Locus)

### Optimizations Tools

[Tools](Optimization Tools)

### Locus Database

Locus saves into a database information about each search, configuration, experiment, variant, and environment variable for all the executions done on the same directory. By default, the system saves the database in the `./locus.db` directory.

When the option `--dbseeds [n]` is used, the system fetches from the database the `n` fastest variants found in searches that used the same Locus optimization file as the one in the current search.
The fetched `n` variants are used as initial seeds by the search methods. They are evaluated before the search starts and may provide relevant information to guide the black-box optimization algorithms, especially in large, high-dimensional spaces.
Each variant may execute multiple times, and we refer to these executions as experiments.
Each experiment may save multiple metrics (e.g., timers) into the database. The system uses the 'first' metric of the database table to select the `n` fastest variants for subsequent searches.

Environment variables used in the Locus optimizations file (e.g., `cc=getenv("ICELOCUS_CC")`) are saved in the database and may be used to characterize different searches (e.g., by a compiler, input dimensions, or flags). 

The hash of the Locus optimization file is part of the search record in the database.
Queries using the Locus optimization file as argument fetch from the database results from all searches that used that same optimization file.
Examples of the use of the database can be [found here](https://bitbucket.org/thiagotei/ice-experiments/src/master/chartscripts/).

TODO:  

* add code regions information to the database.
* add UML representation.

### Locus config file

Locus accepts a `.locus.yaml` with execution arguments that can be used in the place of command-line 
arguments. The extra ones are:  

* `disregardenvvar`: requires `--dbseeds`. The list of variables to not be considered for searches saved in the database. Configurations executed in similar searches saved on database can be used as initial points of the future searches. Beside
improving the search with better than random configurations, this strategy allows a fair comparison among some contexts. For instance, when comparing compilers it is necessary to make sure that the same configuration were tested with all of them. Otherwise, they are compared through the execution of different configurations.