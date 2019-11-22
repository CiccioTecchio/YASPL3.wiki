## Lexical specification
| Class | Lexem |
|:-----:|:-------:|
|  HEAD |   head    |
| START |   start    |
| COLON |  :     |
| SEMI  |  ;     |
| INT   |   int    |
| BOOL  |   bool    |
| DOUBLE|   double    |
| STRING|   string    |
| CHAR  |   char    |
| COMMA |   ,    |
| DEF   |   def    |
| LPAR  |   (    |
| RPAR  |   )    |
| LGPAR |   {    |
| RGPAR |   }    |
| READ  |    ->   |
| WRITE |    <-   |
| INC   |    ++   |
| DEC   |    --   |
| PLUS  |    +   |
| MINUS |    -   |
| TIMES | *|
| DIV   | /|
| MOD   | mod|
| INT_CONST | [0-9]+|
| DOUBLE_CONST | [0-9]+("."[0-9]+)?|
| STRING_CONST | \\"~\\" |
| CHAR_CONST | '.?'|
| TRUE  | true|
| FALSE | false|
| ASSIGN| =|
| IF    | if|
| THEN  | then|
| FOR   | for|
| WHILE | while|
| DO    | do|
| ELSE  | else|
| GT    | >|
| GE    | >=|
| LT    | <|
| LE    | <=|
| EQ    | ==|
| NOT    | not|
| AND    | and|
| OR    | or|
| IN      | in|
| OUT      | out|
| INOUT      | inout|
| ID     | ([:jletter:] \| "\_" ) ([:jletterdigit:]\|[:jletter:] \| "\_" )\* |
| LINE COMMENT      | //|
| BLOCK COMMENT      | /* ~ */|
|  WHITE SPACE     | \\r\|\\n\|\\r\\n\| [ \\t\\f]|


