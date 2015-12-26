```
1.  Pieces -> Stmt Pieces | Stmt;
2.  Stmt -> IfStmt|EachStmt|NodesList
3.  IfStmt -> '{if' Expr '}' Stmt {'{else if' Expr '}'} Stmt ['{else}'] Stmt '{/if}';
4.  EachStmt -> '{each' Expr 'as' Expr [',' Expr] '}' Stmt '{/each}'

5.  NodesList -> Node NodesList
6.  Node -> Tag | Text
7.  Tag -> '<' TagName [Attrs] ('/>' | '>' Pieces '<' TagName '/>')
8.  TagName -> (Word | Inter)

9.  Attrs -> Attr Attrs
9.1 Attr -> KEY['=' Value]|
9.2 KEY -> WORD|Attr_Stmt

/* sholud concat all '<', '/>' when not in right contet of '/>', '<' */
10. Text -> /^[^\<\{]|[^\<\{]$/
11. Inter -> '/{^(each\s|if\s)[\s\S]+?}/'
12. Expr -> arbitary string after in 3, 4
13. Word

/////////////////////////////////////////////////////////////

<div {name}={value}></div>

<div {name}={value} 
     {if isValue} 
       {if isNetr}
         name={value} 
       {else}
         {lucy}=lucy
       {/if}
     {else} 
       name=lucy 
     {/if}
     attr={value}
     attr="checked"
     attr=checked>
 </div>


```