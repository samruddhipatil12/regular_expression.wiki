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
         Explanation: 
  ### 2. Password
         Password : Samruddhi@
         REGEX : [A-Z]{3,50}(@)
  ### 3. Username 
         Username : Sayee patil
         REGEX : [A-z ]{3,50}
  ### 4. Mobile No
         Mobile no : +91 1234567809
         REGEX : \+91\s\d{10}
         Explanation:
                     \+91: Matches the literal characters "+91".
                     \s: Matches any whitespace character.
                     \d{10}: Matches exactly 10 digits.
  ### 5. IFSC Code
         IFSC : HDFC0001234
         REGEX : [A-Z]{4}0[A-Z0-9]{6}
         Explanation:
                    [A-Z]{4}: Matches exactly 4 uppercase alphabetic characters (bank code).
                    0: Matches the reserved '0'.
                    [A-Z0-9]{6}: Matches exactly 6 alphanumeric characters (branch code).
  ### 6. Date of birth 
         Date : 12-10-2003
         REGEX : \d{2}-\d{2}-\d{4}
         Explanation:
                   \d{2}: Matches exactly two digits (day).
                    - Matches the hyphen separator.
                   \d{2}: Matches exactly two digits (month).
                    - Matches the hyphen separator.
                   \d{4}: Matches exactly four digits (year).
  ### 7. Credit card number
         credit card no : 4024 0071 2345 6789
         REGEX : ^4\d{3}\s?\d{4}\s?\d{4}\s?\d{4}$
         Explanation:
                   ^: Start of the string anchor.
                   4: Matches the starting digit of Visa cards.
                  \d{3}: Matches exactly three digits.
                  \s?: Matches zero or one whitespace character (optional space).
                  \d{4}: Matches exactly four digits.
                  \s?: Matches zero or one whitespace character (optional space).
                  \d{4}: Matches exactly four digits.
                  \s?: Matches zero or one whitespace character (optional space).
                  \d{4}: Matches exactly four digits.
                  \s?: Matches zero or one whitespace character (optional space).
                  \d{4}: Matches exactly four digits.
                  $: End of the string anchor.
  ### 8. IP Address
         Id : IPv4
         REGEX : \b(?:\d{1,3}\.){3}\d{1,3}\b
         Explanation:
                  \b: Word boundary to ensure that the match is a complete IP address.
                  (?:\d{1,3}\.){3}: Non-capturing group to match three sets of digits followed by a period (for the first three octets of the IP 
                   address).
                 \d{1,3}: Matches one to three digits (representing each octet of the IP address).
                 \.: Matches a literal period (separator between octets).
                 \b: Word boundary to ensure that the match is a complete IP address.
  ### 9. URL 
         url :https://www.example.com/page123
         REGEX :^(https?|ftp):\/\/[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}(\/\S*)?$
         Explanation:
                 ^: Start of the string anchor.
                 (https?|ftp): Matches either "http", "https", or "ftp".
                  :\/\/: Matches the colon and double slashes after the protocol.
                  [a-zA-Z0-9.-]+: Matches one or more alphanumeric characters, dots, or hyphens in the domain name.
                  \.: Matches a literal dot (separator between domain and top-level domain).
                  [a-zA-Z]{2,}: Matches at least two or more alphabetic characters for the top-level domain.
                 \/\S*)?: Matches zero or one occurrence of a forward slash followed by zero or more non-whitespace characters (optional path and query 
                 string).
                $: End of the string anchor.
  ### 10. Hexadecimal Color Code
         code : #3CB371
         REGEX :(#)[0-9A-Fa-f]{6}


   
