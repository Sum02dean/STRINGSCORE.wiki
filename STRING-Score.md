Task Description:
To improve a score which gives the probability that a particular protein pair are interacting or not.
The current score is based on a naive Byes implementation which assumed conditional independence across several "channels".
These are:
* Gene Fusion
* Gene neighbourhood
* Neighborhood transferred 
* Gene co-expression
* Gene co-expression transferred
* Gene co-occurance
* Pull-down experiments
* Pull-down experiments transferred
* Text-mining
* Databases
* Database transferred
* Homology


* Textmining transferred 
* Combined_score



Score calibration
Using KEGG pathway we convert prior score information into a posterior score for any given piece of information. 
