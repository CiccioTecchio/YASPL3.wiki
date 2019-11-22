The semantic specification is divided into two parts the fist part is the management of the scope, the secondo is the type checking

## Scope system
The scope system is implementend in the **ScopeCheckerVisitor** class, the variable need to be declared before the statements.  
1. **Global scope**: it is present between **head** and the first occurrence of **def** or when **start** was declared
2. **Def scope**: this is the scope of a function 
3. **While/For/if-then/if-then-else**: within these instructions a new scope is created

## Param system
The param of a function need the **in**/**out**/**inout** keyword before the type and id declaretion.  
1. **in**: indicates a read-only parameter
2. **inout**: indicates a read and write parameter
3. **out**: indicates a write-only parameter

### Passign params in innested functions
If you are in a function _A_ and you need to call a function _B_ and _B_ need to be called with params of _A_.  
The possible combinations with which parameters can be passed are

|  **A** | **B** |
|:-----:|:----:|
|in|in|
|in|inout|
|out|out|
|out|inout|
|inout|inout|

## Type system
The type system is implementend in the **TypeCheckerVisitor** class. In the following table are present all the possible operation between type. 

### Arithmetic operations
These are the types that can be added to, subtracted from, multiplied and divided between them

|  **Op1** | **Op2** | **Return** |
|:-----:|:----:|:---:|
|  int |    int  |  **int**   |
|  int |    double  |   **double**  |
|  double |    int  |   **double**  |
|   double  |  double    |  **double**   |

### Equal operation
These are the types that can be compared with the operator ==

|  **Op1** | **Op2** | **Return** |
|:-----:|:----:|:---:|
|  int |    int  |  **bool**   |
|  int |    double  |   **bool**  |
|  string |    string  |   **bool**  |
|   double  |  int    |  **bool**   |
|   double  |  double    |  **bool**   |
|   char  |  char    |  **bool**   |
|   bool  |  bool    |  **bool**   |

### Relation operations
These are the types that can be compared with the operator <, <=, >, >=

|  **Op1** | **Op2** | **Return** |
|:-----:|:----:|:---:|
|  int |    int  |  **bool**   |
|  int |    double  |   **bool**  |
|  string |    string  |   **bool**  |
|   double  |  int    |  **bool**   |
|   double  |  double    |  **bool**   |
|   char  |  char    |  **bool**   |

### Assign operation
These are the types that can be assigned with the operator =

|  **Op1** | **Op2** | **Return** |
|:-----:|:----:|:---:|
|  int |    int  |  **int**   |
|  int |    double  |   **int**  |
|  string |    string  |   **string**  |
|  string |    char  |   **string**  |
|   double  |  int    |  **double**   |
|   double  |  double    |  **double**   |
|   char  |  char    |  **char**   |
|   bool  |  bool    |  **bool**   |

### Uminus operation
The uminus operation is possible only on type **int** and **double**

### Increment and Decrement operation
The increment and Decrement operation is possible only on type int
