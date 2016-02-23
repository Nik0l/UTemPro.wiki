_Type_: Integer

Some of the users of _Stack_ _Overflow_ (~60%) have written their location in a text form. 

We used Geographic Information Retrieval services ([GeoPy](http://geopy.readthedocs.org/en/0.97.1/#) library) to extract these geographical locations. For example, if a user wrote "I live in Miami" then the Location would be extracted as "USA, FL, Miami".

Then the location of each user was transformed to an integer corresponding to a unique location. For example, if two users are from the same location, then this value will be the same.

[Back to features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment)