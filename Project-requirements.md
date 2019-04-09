# ToDo
## Generator engine
* generate any long sequence of passwords
* start from most probable and obvious
* apply mutations on sequence based on popular symbols replacements (ex. a => @)
* apply mutations based on word transformation (change word order)
* save any generated passwords (better save set up state) in order to not repeat previous once if run twice

## Social networks search engine
* crawl through open resources and form a list of key words, phrases, symbols
* range list according to frequency of occurrence among collected info (better to do it with weights)
* attach most popular resources crowlers
* (optical) prepare infrastructure for adding any new resource handler 

## Interface 
Input is a config file with name or setup for social network engine. Including sources range.
GUI = config set up.
Output - list of passwords ordered by probability. 
Add feature for exclusion of all possible passwords from the given list. 