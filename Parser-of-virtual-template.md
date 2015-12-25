## Tokens Definition.

Define tokens(non-terminal symbols) below for grammar of virtual-template:

```
<GT, >>
<LT, <>
<TEXT, `a part of text string`>
<QUOTE, ">
<SINGLE_QUOTE, '>
<EUQAL, =>
<SLASH, />
<OPEN_TAG, {{>
<CLOSE_TSG, }}>
<COMMENT, <!-- ... -->>
```

## Basic Grammar

Grammar Framework

```
S -> TE {TTTTTTT repeated structure}
E -> S|ε
T -> EleNode
  -> TextNode
```

EleNode
```
```

TextNode
```
```