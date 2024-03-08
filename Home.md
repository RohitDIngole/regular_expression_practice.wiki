
                     Regular Expression

***
             . Regular  Expression  is sequence of pattern pattern that form a search pattern. It used for pattern matching within the String.

             .Regular Expression used in various programming language ,text editors, and utilities to perform tasks such as searching, matching, and 
                manipulating text.

             .A pattern consists of one or more character literals, operators, or constructs.

             .Regular Expression format is [a-zA-Z]{length of string}.[] in this we can put number ,characters ,special characters .{} in this bracket we 
               define the length of the string min and max. () this for fixed character set.
  
              
             Example :

                1. Email

                  Email=rohitingole@gmail.com
                  REGEX=[a-z]{3,40}(@)[a-z]{4,40}(.)[a-z]{4,40}

                 2. password

                  password=rohit@ingole
                  REGEX=[a-z]{4,20}(@)[4,20]

                 3. Username

                   Username=Rohit ingole
                   REGEX=[a-zA-z]{3,10}( )[a-zA-Z]{3,10}

                 3. Mobile Number

                  Mobile No=Rohit ingole
                  REGEX=\+\d{2}\s\d{10}

                 5. Date

                  Date=01/01.2024
                  REGEX=\d{2}-\d{2}-\d{4}

                6. IFSC

                 IFSC : HDFC0001234
                 REGEX : [A-Z]{4}0[A-Z0-9]{6}

                7.Account No
                 
                 IFSC : 7449 4555 0000
                 REGEX : ^4\d{3}\s?\d{4}\s?\d{4}$

               8.IP Adress
                 
                 ID : IPv4
                 REGEX :\b(?:\d{1,3}\.){3}\d{1,3}\b

                9.URL
                 
                 url: https://www.example.com
                 REGEX :^(https?|ftp):\/\/[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$

                10.HexaDecimal Color Code
                 
                 code: #3CB371
                 REGEX :(#)[0-9A-Fa-f]{6}
                    

