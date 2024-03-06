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
  ### 3. Username 
         Username : Sayee patil
         REGEX : [A-z ]{3,50}
  ### 4. Mobile No
         Mobile no : +91 1234567809
         REGEX : \+91\s\d{10}
  ### 5. IFSC Code
         IFSC : HDFC0001234
         REGEX : [A-Z]{4}0[A-Z0-9]{6}
  ### 6. Date of birth 
         Date : 12-10-2003
         REGEX : \d{2}-\d{2}-\d{4}
  ### 7. Credit card number
         credit card no : 4024 0071 2345 6789
         REGEX : ^4\d{3}\s?\d{4}\s?\d{4}\s?\d{4}$
  ### 8. IP Address
         Id : IPv4
         REGEX : \b(?:\d{1,3}\.){3}\d{1,3}\b
  ### 9. URL 
         url :https://www.example.com/page123
         REGEX :^(https?|ftp):\/\/[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}(\/\S*)?$
  ### 10. Hexadecimal Color Code
         code : #3CB371
         REGEX :(#)[0-9A-Fa-f]{6}


   
