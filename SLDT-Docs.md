*** CHANGES SUGGESTED ***

![image](https://user-images.githubusercontent.com/110388121/183378603-4fb16d7d-1297-4792-8981-bba755975a56.png)
![image](https://user-images.githubusercontent.com/110388121/183378739-d012a55f-0fa9-40e0-af58-f2e15dec68e8.png)

1. The required admin rights must be indicated during installation.
2. When opening the file, the link cannot be found. How is the problem solved? At least 2 out of 4 users had the problem.
3. The question is to be clarified whether a glossary is really necessary since the abbreviations are written for the first time in the following, containing a translation set in brackets. The question is whether there is another detailed explanation required. A certain basic understanding should be assumed here.
4. Coding is not standardized, for example the country code. https://de.wikipedia.org/wiki/ISO-3166-1-Kodierliste
5. Note missing in which software I write a ttl model. (Word....)
6. Description missing for fast modeling Navigation window cannot be hidden.


*** DOCUMENTATION START ***

BAMM method documentation, tool and training

Slide Set: BAMM Introduction


[BAMM-Modeling-Catena-X.pptx](https://github.com/Sujit-Kumar-ZF/sldt-semantic-models/files/9503898/BAMM-Modeling-Catena-X.pptx)


BAMM Modeling methodology Digital Twins
Introduction
A [Digital Twin](https://confluence.catena-x.net/pages/viewpage.action?pageId=10389749) System forms the basis for comprehensive digitization of production and logistics by gradually creating consistent data homogeneity and interoperability.


![image](https://user-images.githubusercontent.com/105782625/188820652-cdeacad3-8a63-41ce-888d-0041c87f1a39.png)

 
Any asset — it can be an actual physical asset like a drilling machine but also something virtual like a web service — has a digital representation with consistent semantics, called a Digital Twin. Digital Twins represent those assets and services and provide a shell for their Aspects which define the functionality the Digital Twin supports. Aspects provide the actual data of the Digital Twin that clients can use. Think of an Aspect as a live thing, i.e., a service that can be queried to retrieve current or aggregated data. The data can be anything from a single numeric value — e.g., a temperature sensor — to a complex block of data.
Each Aspect references a concrete Aspect Model. This model describes in a formal, i.e., machine readable, format, how an Aspect is structured and what the data actually means. The model describes for example the used physical unit and possible value range of the temperature sensor. Note that even in this simple example, a conventional approach could not satisfyingly answer the question of where this kind of information would otherwise live — in the sensor’s data sheet that is only a human-readable document? In the Aspect’s API documentation that is also only human-readable? Should the information about the sensor’s physical range be hard-coded in the Aspect and included in each service reply, even though it never changes? By expressing it in the Aspect model, the Aspect’s semantics can be made available to consumers of the data in a way that opens up new possibilities.

Therefore, an Aspect model contains both information about runtime data structure (e.g., that there is a property in the data called "temperature", and that it has a numeric value) and information that is not part of the runtime data (e.g., the unit or range). It does not, however, contain actual runtime data (e.g., a numeric value representing the current temperature), as this will be delivered by an Aspect conforming to this Aspect model. The combination of raw runtime data and its corresponding Aspect model yields information.
To specify an Aspect Model, the BAMM Aspect Meta Model (BAMM) [[bamm](https://openmanufacturingplatform.github.io/sds-bamm-aspect-meta-model/bamm-specification/snapshot/index.html)] is used.