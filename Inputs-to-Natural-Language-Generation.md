In general terms, we can characterize the input to a single invocation of an NLG system (whether this is an execution of a single-interaction system, as defined above, or a call to generate an utterance or response in the NLG component of a dialogue system) as a four-tuple (k, c, u,d), where 
* k is the KNOWLEDGE SOURCE to be used
* c is the COMMUNICATIVE GOAL to be achieved
* u is a USER MODEL
* d is a DISCOURSE HISTORY. 

In case of a weather report for example the tuples would be
* K - Historical information of weather collected at a uniform interval
* c - Communicative goal like that of summarization of a month. This can be either a describe or inform goal eg: Describe the weather over last week or compare the weather with last year
* u - user model based on the user reading the report. If it is a CEO the information can be different rather than one that pertains to a store manager
* d - Discourse history based on past reports generated