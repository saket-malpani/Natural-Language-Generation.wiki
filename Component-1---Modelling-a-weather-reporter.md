To conceptualize the structure of the document the best way is to start with the text that has been going out for sometime. Looking at the text we found few elements which were core to conceptualizing the framework
1. Generally texts are concerned with explaining weather system over a period of time
2. In case of anomalous weather conditions, they are clearly called out and their impact on sales is measured.  
3. The texts also often mention specific periods of some number of days in duration
4. Sometimes we compare a property of the current month (for example, its rainfall to the average of all instances of that month. To cater for this, we will assume that our domain model also has a class generic-month whose instances are January, february,..., december; which hold general information about months, such as the average rainfall in this month in past years

From this we can build the following structure to the weather information

<img width="505" alt="Document plan for weather" src="https://user-images.githubusercontent.com/37473989/131249272-abb136ce-b8a6-4224-b7dc-c856bf07e710.PNG">

The above diagram shows the components of the structure needed. The tree starts with Time Span being the primary component. There are two types of time span that are generally encountered
1. Conventional - Summarizes the entire week, month or year
2. Ad-Hoc - Summarizes spells of few days within the month that interest us
A user might want to inform or compare the weather attributes. If we are informing then details like total, average, minimum and maximum are generally used. If we want to compare we need to refer to another dataset called Generic dataset in the data. This has various attributes like Total, Average, Min. and Max for the year as well as a running totals and averages for last few years so that we can compare across timelines. Once we have defined the content we need to decide on how to represent the information. As shown in the figure there are multiple ways to represent the same information like numeric value, superlatives or binary information. 

**Defining Messages**

Looking at past reports, we understood that there are few classes of messages being shared
1. Standard messages
    * MonthlyRainfallMessage
    * MonthlyTemperatureMessage
    * TotalRainSofarMessage
    * MonthlyRainyDaysSoFarMessage
    * Avg.MonthlySunshineHoursMessage
    * MaxSunshineHourDatesMessage
    * MinSunshineHourDatesMessage
2. Significant Event Messages
    * RainSpellMsg
    * TemperatureSpellMsg
    * SunshineSpellMsg
    * RainEventMsg
    * TemperatureEventMsg
    * SunshineEventMsg

To communicate information about a month, for example, we would first figure out if the month is a normal month or deviates significantly from the norm (decided based on business understanding). We then look into specific events and understand which event is significant and include it into the message corpus. It is then the role of the linguistic processing stage to determine how this gets mapped into lexical elements or phrases such as well above average. This can be done easily by mapping different temperature intervals to specific situations like **Above 40** would be **extremely hot**. 


**Domain modelling**
One of the ways to create domain model is to analyze the corpus of text sent earlier and combine it with analysis from different experts to ensure everything is covered in correct manner. Usual steps in this kind of modelling can be represented as below

![image](https://user-images.githubusercontent.com/37473989/131250405-fdead984-a8db-40ac-87b2-6f6a61895f23.png)

A sample of the text is chosen which is a good representation of the text corpus. This text is then split into sentences and each sentence into its constituents. We then group the constituents into classes and then build a domain model which represents the underlying structure of the class.

