```
S -> Stmt S | Stmt;
Stmt -> IfStmt|EachStmt|NodesList
IfStmt -> '{if' Expr '}' Stmt {'{else if' Expr '}'} Stmt ['{else}'] Stmt '{/if}';
EachStmt -> '{each' Expr 'as' Expr [',' Expr] '}' Stmt '{/each}'
NodesList -> Node NodesList
Node -> Tag | Text
Tag -> '<' TagName [Attrs] ('/>' | '>' Children '<' TagName '/>')
TagName -> (Word | Inter)
Text
Children
Expr
Word
Inter

```