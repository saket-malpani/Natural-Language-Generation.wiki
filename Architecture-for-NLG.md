When producing an output text from a list of inputs we need to take a number of decisions around how the text will be generated and the correct representation of the same. We can broadly characterize the process in terms of following tasks
1. Content Determination - Determines what content should go into the report
2. Document Structuring - decides how chunks of content should be structured. This is more like the structural aspect of the document planning
3. Aggregation - decides how structure created should be grouped into sentences / paragraphs and the order of information expression
4. Lexicalization - decides what specific words would enable the content to be created
5. Referring Expression Generation - decides what expressions should be used to refer to entities. This is also a part of content determination.
6. Linguistic Realization - converts abstract representation of sentences into real text
7. Structure Realization - converts abstract representation of paragraphs into mark up symbols understood by the document presentation planner.

** Content Determination**
Content determination is the task of identifying the right content to be represented. The choice of content is dependent on a variety of factors:
1. Communicative goals - Deciding what information is to be presented - is it inform or describe goal
2. Content - decides the content as per the audience. For eg: if it is for a novice the information should be elaborate with probably definitions of various items in the text whereas for an expert such text might not be useful.
3. Constraints - Constraints play an important role in defining what information is included. eg: one might want a rainfall element in text only if rainfall crosses a particular threshold or one might constrain the length of paragraph and chose only most relevant text that can fit !
4. Data - Underlying data will play a big role in what information can be represented

**Document Structuring**
Once the content to be presented is decided, we can start structuring the way it ought to be presented. This is a hierarchical decision making process wherein the constituents of the tree can be defined in two ways:
1. What the information is about. Eg: information on rainfall may be followed by information on temperature
2. Information may be presented in ways that indicate the particular DISCOURSE RELATIONS that hold between elements of the text. For example, a text might characterise the month's temperature in rather general terms and then go on to elaborate on this general characterisation in some detail. We can then think of the second part of the text as being related to the first by means of a discourse relation of **Elaboration**.

For example content related to weather description and weather elaboration can be generated in chunks by the content determination system whereas the document structuring module would tell the system to structure in a way that description comes first and then elaboration.

**Lexicalization**
LEXICALISATION is the problem of choosing the content words - nouns, verbs, adjectives, and adverbs - that are required in order to express the content selected by the content determination system. Lexicalization depends largely on context. In systems where the content does not depend on user is relatively simpler than one where content varies by user.

**Referring Expression Generation**
REFERRING EXPRESSION GENERATION is concerned with how we produce a description of an entity in a given context. Any single entity can be expressed in multiple ways and one has to think about the right way in terms of the context in which the entity is being described.

**Aggregation**
Appropriate use of aggregation can significantly enhance the fluency and readability of a text. For example consider the following sentences : 
1. I live in Bangalore. 
2. Bangalore has good climate. 
3. Bangalore is IT Capital. 
4. Bangalore has many job opportunities. 

These can be aggregated into following sentences for better readability:
I live in Bangalore which is a city with good climate. Bangalore is also the IT capital of India and has many job opportunities.

**Linguistic Realization**
Linguistic Realization is the process of applying morphological rules to words to make them coherently sounding sentences. What this would mean in the context of other parts is that if the earlier processes have determined that the content to be generated is about a particular rain spell by describing the duration of that spell and its beginning and end; the linguistic realisation process may decide to realise this information via the following
sentence - "It rained for eight days from the 1 lth to the 18th". Here, the syntactic component of the realiser has decided to add the function words
for, from, and to to mark those parts of the sentence which specify the duration, beginning, and end of the spell in question; and the morphological component has produced the past tense form rained from the root form **rain**, and the plural nominal form days of the root word **day**.
 