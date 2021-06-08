## Locus/ICE detailed description

### Locus programming language

[Locus Optimization File Syntax and Semantics](Locus)

### Optimizations Tools

[Tools](Optimization Tools)

### Locus Database

Locus now has database that includes searches, configurations, experiments, variants, environment variables
for all the executions done on the same dir.
The database is saved on `locus.db` directory.

Each experiment now saves multiple timers on the database. It assumes data the first time is the metric to be used by another searches and to be select the best variant.


The results can be queried from the database based on the on Locus optimization file used to carry out each search.
Examples of the use of the database can be [found here](https://bitbucket.org/thiagotei/ice-experiments/src/master/chartscripts/).

Environment variables used in the Locus optimizations file (e.g., `cc=getenv("ICELOCUS_CC")`) are saved in the database and may be used to characterize different searches (e.g., by compiler, input dimensions, or flags). 

TODO:  

* add code regions information to the database.
* add UML representation.

### Locus config file

Locus accepts a `.locus.yaml` with execution arguments that can be used in the place of commnand-line 
arguments. The extra ones are:  

* `disregardenvvar`: requires `--dbseeds`. The list of variables to not be considered for searches saved in the database. Configurations executed in similar searches saved on database can be used as initial points of the future searches. Beside
improving the search with better than random configurations, this strategy allows a fair comparison among some contexts. For instance, when comparing compilers it is necessary to make sure that the same configuration were tested with all of them. Otherwise, they are compared through the execution of different configurations.