The first time you attempt to look into the ECCE code you may be a bit overwhelmed. It helps to have an idea of where different aspects of the code is located, so here is a very, very brief overview:

## Version number

* data/client/config/Version -- contains the version number of the code. Important to know and to updated.

## Setting up computations

* scripts/codereg -- you have a *theory.py and a *runtype.py for each computational code. To add new features, edit these files, in particular the runtype one.

## Parsing output

* scripts/parsers -- different rules/codes to parse the output -- and in input! -- are located here. 
ai.* is used to generate the input file before job submission
* *.expt parses the output and generates .frag, .basis and .param files (job description files)

The most important files for bug fixes, however, are  

* the *.desc file -- this tells ECCE when a particular property has popped up in the output file and what script to call to extract the correct information, how often (all occurrences or the last one) etc.
* the 'other' files, such as gauss-03.geomtrace, that get called by the *.desc file then parses the output, extracts the data and prints it so ECCE can retrieve it.

## Queues

Queue manage support is handled by 
* siteconfig/QueueManagers
* scripts/eccejobmonitor