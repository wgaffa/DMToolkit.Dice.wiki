```
/* bottlecaps.de/rr/ui */

Digit ::= [0-9]
NonZero ::= [1-9]
AlphaChar ::= [a-zA-Z]
AlphaNumeric ::= AlphaChar | Digit
Integer ::= NonZero Digit*
Decimal ::= ('0' | Integer) '.' Digit+
Number ::= Integer | Decimal

Dice ::= Integer? 'd' Integer
DiceNotation ::= Dice (Keep | Drop)?
Keep ::= '(k' Integer ')'
Drop ::= '-' ('L' | 'H')
Repeat ::= Integer 'x' Factor

Id ::= AlphaChar (AlphaNumeric | '_')*

Factor ::= '-'? Number | Id | DiceNotation | FuncCall | '(' Expr ')'
Term ::= Factor (('*' | '/') Factor)*
Expr ::= Term (('+' | '-') Term)*

VarDecl ::= Id Id ('=' Expr)?
DefDecl ::= 'def' Id '=' Expr
Assignment ::= Id '=' Expr

FuncDecl ::= Id Id '(' Params? ')' Block 'end'
Params ::= Id Id (',' Params)*

FuncCall ::= Id '(' (Expr (',' Expr)*)? ')'

StatementOneLine ::= Expr ';'?
Statement ::= (VarDecl | DefDecl | Assignment | Expr ) ';'
Declarations ::= FuncDecl

Block ::= (Declarations | Statement)*
Program ::= StatementOneLine | Block
```