```
1.  Pieces -> Stmt Pieces | Stmt;
2.  Stmt -> IfStmt | EachStmt | NodesList
3.  IfStmt -> '{if' tk_expr '}' [Pieces] {'{else if' tk_expr '}' [Pieces]} ['{else}' [Pieces]] '{/if}';
4.  EachStmt -> '{each' tk_expr 'as' tk_expr [',' tk_expr] '}' [Pieces] '{/each}'

5.  NodesList -> Node NodesList
6.  Node -> Tag | tk_text
7.  Tag -> '<' TagName [Attrs] ('/>' | '>' [Pieces] '<' TagName '/>')
8.  TagName -> (tk_word | tk_inter)

10. Attrs -> Attr_stmt Attrs | Attr_stmt
11. Attr_stmt -> Attr_if | Attr_each | tk_attr_str | tk_inter 
12. Attr_if -> '{if' tk_expr '}' [Attrs] {'{else if' tk_expr '}' [Attrs]} ['{else}' [Attrs]] '{/if}'
13. Attr_each -> '{each' tk_expr [',' tk_expr] '}' [Attrs] '{/each}'

/* sholud concat all '<', '/>' when not in right contet of '/>', '<' */
tk_text -> /^[^\<\{]|[^\<\{]$/
tk_inter -> '/{^(each\s|if\s)[\s\S]+?}/'
tk_expr -> arbitary string
tk_word
tk_attr_str -> string doesn't start with '{' and doesn't end with '{' or '/>' or in (single, double) quote.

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