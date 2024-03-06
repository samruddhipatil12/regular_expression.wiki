# Regular Expression 
 
  * A regular expression is a pattern that the regular expression engine attempts to match in input text.
  * A pattern consists of one or more character literals, operators, or constructs.
  * Regular Expression format : 
     [a-zA-Z ]{length}
     [] : allowed characters , numbers , special characters 
     {} : min and max length of character written in [] 
     () : fixed character set 

  ## Examples : 

  ### 1. Email  
         Email : Shourya@gmail.com
         REGEX : [A-Z]{3,50}(@)[a-z]{3,50}(.){2,5}
  ### 2. Password
         Password : Samruddhi@
         REGEX : [A-Z]{3,50}(@)
   
