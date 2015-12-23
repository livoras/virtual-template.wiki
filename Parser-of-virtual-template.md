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

```
<elements> -> <element><elemetns>
            | <element>
            | <string>

<element> -> <open><attrs><open-left><children><close>
           | <open><attrs>/<open-left>

<children> -> <elements>
            | ε

```
