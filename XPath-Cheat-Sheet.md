## Node Types
* Element, Attribute, Text, Namespace, Processing-instruction, Comment, Document nodes

## Node Relationships
* Parent, Child, Siblings, Ancestors, Descendants

## Selectors
|XPath Expression|Selects|
| ------- |-------------|
|`node-name` | All nodes with the name _node-name_|
|`/`| Root node|
|`/first-element`| Root element|
|`//`| Nodes anywhere in the document|
|`.`| Current node|
|`..`| Parent node|
|`@`| Attribute node|
|`*`| Any element node|
|`@*`|Attribute node|
|`node()`|Any node of any kind|
|`text()`|Text node|

## Axes
|Name|Selects|
| ------- |-------------|
|`ancestor`|All ancestors (parent, grandparent, etc.) of the current node|
|`ancestor-or-self`|All ancestors (parent, grandparent, etc.) of the current node and the current node itself|
|`attribute`|All attributes of the current node|
|`child`|All children of the current node|
|`descendant`|All descendants (children, grandchildren, etc.) of the current node|
|`descendant-or-self`|All descendants (children, grandchildren, etc.) of the current node and the current node itself|
|`following`|Everything in the document after the closing tag of the current node|
|`following-sibling`|All siblings after the current node|
|`namespace`|All namespace nodes of the current node|
|`parent`|Parent of the current node|
|`preceding`|All nodes that appear before the current node in the document, except ancestors, attribute nodes and namespace nodes|
|`preceding-sibling`|All siblings before the current node|
|`self`|Current node|

## Predicates
|Name|Selects|
| ------- |-------------|
|`[1]`|First element|
|`[last()]`|Last element|
|`[position() > 2]`|Elements whose positions are greater than 2|
|`[@attribute-name]`|Elements that have the attribute attribute-name|

## Operators
|Operator|Description|
| ------- |-------------|
|`\|`|Computes two node-sets|
|`+`|Addition|
|`-`|Subtraction|
|`*`|Multiplication|
|`div`|Division|
|`=`|Equal|
|`!=`|Not equal|
|`<`|Less than|
|`<=`|Less than or equal to|
|`>`|Greater than|
|`>=`|Greater than or equal to|
|`or`|or|
|`and`|and|
|`mod`|Modulus (division remainder)|

## String Functions
|Function|Pattern|
| ------- |-------------|
|`substring()`|substring(string,start,len) or substring(string,start) |
|`string-length()`|string-length(string)|
|`contains()`|contains(string1,string2)|
|`normalize-space()`|normalize-space(string)|
|`starts-with()`|starts-with(string1,string2)|
|`ends-with()`|ends-with(string1,string2|
|`substring-before()`|substring-before(string1,string2)|
|`substring-after()`|substring-after(string1,string2)|
|`concat()`|concat(string,string,...)|
|`matches()`|matches(string,pattern)|
|`replace()`|replace(string,pattern,replace)|
|`tokenize()`|tokenize(string,pattern)|


_Adapted from [XPath Tutorial](https://www.w3schools.com/xml/xpath_intro.asp) by Annie Glerum October 18, 2017_