In this chapter I will describe the syntactic specification of YASPL 3, the implementation of the specification in JavaCup is [here](https://github.com/CiccioTecchio/YASPL3/blob/master/src/main/java/com/cicciotecchio/yaspl/lexcup/Parser.cup).  
The **terminal** of this grammar have been described in [Lexical Specification](https://github.com/CiccioTecchio/YASPL3/wiki/Lexical-specification) chapter, the **non terminal set** is  
{  
Programma, Decls, Statements, Var_decl, Type, Var_decls\_init,  
Var\_init\_value, Vars, Def\_decl, Var\_decls,Par\_decls, Par\_type,   
Body, Stat, Args, Expr  
}  
## The grammar
```jflex
Programma ::= HEAD Decls START Statements  

Decls ::= Var_decl Decls  
      |  Def_decl Decls  
      | /*epsilon*/  
      ;
        
Statements  ::= Stat Statements  
            |  /*epsilon*/  
            ;
              
Var_decl    ::= Type Var_decls_init SEMI  
            ;
  
Type        ::= INT  
            |  BOOL  
            |  DOUBLE  
            |  STRING  
            |  CHAR
            ;

Var_decls_init  ::= ID Var_init_value COMMA Var_decls_init
                |   ID Var_init_value
                ;

Vars        ::= ID COMMA Vars
            |   ID
            ;

Def_decl    ::= DEF ID LPAR Par_decls RPAR Body
            |   DEF ID LPAR RPAR Body
            ;

Var_decls   ::= Var_decl Var_Decls
            |   /*epsilon*/
            ;

Par_decls   ::= Par_type Type ID COMMA Par_decls
            |   Par_type Type ID
            ;

Par_type    ::= IN | OUT | INOUT 
            ;    

Body		::=	LGPAR:lgpar Var_decls:vd Statements:s RGPAR

Stat		::=         Vars READ SEMI									
			|   Args  WRITE  SEMI									
			|   ID  ASSIGN  Args  SEMI							
			|   ID  LPAR Args  RPAR SEMI								
			|   ID  LPAR RPAR SEMI			 	
			|   IF LPAR Expr  RPAR THEN Body  ELSE Body 	            
			|   IF LPAR Expr  RPAR THEN Body        	        			
			|   FOR  LPAR ID  COLON Expr  COLON Expr  COLON INT_CONST  RPAR Body  
			|   FOR  LPAR ID  COLON Expr  COLON Expr  COLON MINUS INT_CONST  RPAR Body 
			|   WHILE LPAR Expr  RPAR DO Body 						    
			|   ID  INC SEMI                                              
			|   INC ID  SEMI                                              
			|   ID  DEC SEMI                                              
			|   DEC ID  SEMI                                              
			;

Args		::=	        Expr COMMA Args
			| 	ID  COMMA Args
			|	Expr
			;

Expr		::=	        Expr   MINUS   Expr
			|	Expr   PLUS   Expr
			|	Expr   TIMES   Expr
			|       Expr   MOD   Expr
			|	Expr   DIV   Expr
			|	Expr   AND   Expr
			|	Expr   OR   Expr
			|	Expr   GT   Expr
			|	Expr   GE   Expr
			|	Expr   LE   Expr
			|	Expr   LT   Expr
			|	Expr   EQ   Expr
			|	MINUS Expr
			|	NOT  Expr
			|	LPAR Expr  RPAR			    
			|	TRUE
			|	FALSE
			|	ID
			|	INT_CONST
			|	DOUBLE_CONST
			|	CHAR_CONST
			|	STRING_CONST
			;            
```

## List of precedences
```jflex
precedence nonassoc  ELSE; 
precedence left PLUS,MINUS,MOD, OR;
precedence left TIMES,DIV,AND;
precedence nonassoc GT, GE, LT, LE, EQ; 
precedence left UMINUS, NOT, COMMA;
```

## Semantic actions
Seeing the implementation of this grammar you can see that next to each production there are semantic actions that will create the nodes of the abstract syntax tree.

## The ASTVisitor class
The ASTVisitor class visit the ast and print it in xml format, the resulting xml is present in the folder **yasplSource** with the name of **ast.xml**