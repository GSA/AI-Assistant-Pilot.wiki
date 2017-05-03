We plan on creating an Alexa skill. (None of these details are written in stone at this point!)

Our _invocation name_: n.i.s.t. metric (skill names are not allowed to have just acronyms as their name)

We plan to have four _intents_: EverdayEstimationIntent, PrefixesIntent, MetricConversionsIntent, and MetricDefinitionsIntent.

Examples of our _utterances_ are as follows:  
User: Alexa, ask NIST metric, how long is a football field?  
	Answer: 90 meters (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, what is the length of a football field?  
	Answer: 90 meters (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, what’s the length of a football field?  
	Answer: 90 meters (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, to tell me the length of a football field.  
	Answer: 90 meters (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, to give me the length of a football field.  
	Answer: 90 meters (given by EverdayEstimationIntent) 
 
User: Alexa, ask NIST metric, how thick is a dime?  
	Answer: 1 millimeter (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, what’s the thickness of a dime?  
	Answer: 1 millimeter (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, what is the thickness of a dime?  
	Answer: 1 millimeter (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, to tell me the thickness of a dime.  
	Answer: 1 millimeter (given by EverdayEstimationIntent)  
User: Alexa, ask NIST metric, to give me the thickness of a dime.  
	Answer: 1 millimeter (given by EverdayEstimationIntent)  

User: Alexa, ask NIST metric, what does the prefix yotta mean?  
	Answer: The prefix yotta means septillion. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, what does the prefix yotta stand for?  
	Answer: The prefix yotta means septillion. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, what’s the definition of the prefix yotta?  
	Answer: The prefix yotta means septillion. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, what is the definition of the prefix yotta?  
	Answer: The prefix yotta means septillion. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, to give me the definition of the prefix yotta.  
	Answer: The prefix yotta means septillion. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, to tell me the definition of the prefix yotta.  
	Answer: The prefix yotta means septillion. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, what is the prefix for septillion?  
	Answer: The prefix for septillion is yotta. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, what’s the prefix for septillion?  
	Answer: The prefix for septillion is yotta. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, to give me the prefix for septillion?  
	Answer: The prefix for septillion is yotta. (given by the PrefixesIntent)  
User: Alexa, ask NIST metric, to tell me the prefix for septillion?  
	Answer: The prefix for septillion is yotta. (given by the PrefixesIntent)

User: Alexa, ask NIST metric, what is the definition of a meter.  
	Answer: The meter is the SI unit of length and is defined as the length of the path traveled by light in vacuum during the time interval of 1/299 792 458 of a second. (given by the MetricDefinitionsIntent)  
User: Alexa, ask NIST metric, what’s the definition of a meter.  
	Answer: The meter is the SI unit of length and is defined as the length of the path traveled by light in vacuum during the time interval of 1/299 792 458 of a second. (given by the MetricDefinitionsIntent)  
User: Alexa, ask NIST metric, to tell me the definition of a meter.  
	Answer: The meter is the SI unit of length and is defined as the length of the path traveled by light in vacuum during the time interval of 1/299 792 458 of a second. (given by the MetricDefinitionsIntent)  
User: Alexa, ask NIST metric, to give me the definition of a meter.  
	Answer: The meter is the SI unit of length and is defined as the length of the path traveled by light in vacuum during the time interval of 1/299 792 458 of a second. (given by the MetricDefinitionsIntent)

User: Alexa, ask NIST metric, what is the temperature on the surface of the sun in Celsius?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, what’s the temperature on the surface of the sun in Celsius?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, to give me the temperature on the surface of the sun in Celsius.  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, to tell me the temperature on the surface of the sun in Celsius.  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, how hot is the surface of the sun in Celsius?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, what is the temperature on the surface of the sun?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, what’s the temperature on the surface of the sun?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, how hot is the surface of the sun?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, what is the temperature on the surface of the sun?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, what’s the temperature on the surface of the sun?  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, to give me the temperature on the surface of the sun.  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)  
User: Alexa, ask NIST metric, to tell me the temperature on the surface of the sun.  
	Answer: The temperature on the surface of the sun is 5,600 degrees Celsius or 5,900 degrees Kelvin or 10,100 degrees Fahrenheit. (given by the MetricConversionsIntent)