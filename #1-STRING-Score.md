Task Description:
To improve a score which gives the probability that a particular protein pair are interacting or not.
The current score is based on a naive Bayes implementation which assumes conditional independence across several "channels".

These are:
* Gene fusion
* Gene neighbourhood
* Neighborhood transferred 
* Gene co-expression
* Gene co-expression transferred
* Gene co-occurance
* Pull-down experiments
* Pull-down experiments transferred
* Text-mining
* Text-mining transferred 
* Databases
* Database transferred
* Homology

Scoring information:
http://version10.string-db.org/help/faq/
* Combined score


Score calibration
Using KEGG pathway we convert prior score information into a posterior score for any given piece of information. 




