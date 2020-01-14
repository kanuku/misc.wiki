

##### What are the descriptions and requirements

##### CODE
 * Check for commented out code (Ask to remove)
 * Are all parameters and variables final?
 * Is the code being checked with a unit-test?


##### Passing of parameters
 * Is the code assuming the parameters are always non null, if so, it needs to check for null arguments.
 * Do the names of parameters make sense? Specially in classes where the logic is trivial or complex.

##### Loggings
 * Is the application logging to files? This should not be the case with docker.
 * When you run the application logs on INFO, do you see unnecessary log lines?

##### Database Relations
 * Are relations mapped correctly? 
 * One to many relations?
 * Many to one relations?
 * How would you map it?


#####




