## BBCodeParser
The main class, that parses string into HTML.

**Methods:**
<br>
_**constructor(bbTags)**_
<br>
Creates a new BBCode parser using the given tags.

**_parseString(content, stripTags)_**
<br>
Parses the given string and returns it as HTML. If _stripTags_ is true, the tags are simply stripped from the string. Defaults to false.

**_treeToHtml(subTrees, insertLineBreaks, stripTags)_**
<br>
Converts the given sub trees into HTML.

**Static functions:**
<br>
_**defaultTags()**_
<br>
Returns default tags.

## BBTag
A BB tag which defines how tags are generated into HTML.

**Methods**
<br>
**_constructor(tagName, insertLineBreaks, suppressLineBreaks, noNesting, markupGenerator)_**
<br>
Parameters description:
* tagName: The name of the tag
* insertLineBreaks: Indicates if the tag inserts line breaks (\n -> `<br>`) in the content.
* suppressLineBreaks: Suppresses line breaks for any nested tag.
* noNesting: If the tags doesn't support nested tags.
* tagGenerator: The HTML generator for the tag. If not supplied the default one is used: `<tagName>content</tagName>`.

**Static functions**
<br>
**_createSimpleTag(tagName, insertLineBreaks)_**
<br>
Creates a tag using the markup generator: `<tagName>content</tagName>`

_**createTag(tagName, markupGenerator, insertLineBreaks)**_
<br>
Creates a tag using the given markup generator.

## BBCodeParseTree
Represents a BB code parse tree.

**Methods**
<br>
_**constructor(treeType, content, attributes, subTrees)**_
<br>
Parameters description:
* treeType: The type of the tree (Root, Text, Tag).
* content: The text content of the tree (can be null).
* attributes: The attributes for the tree-
* subTrees: The sub trees.

**_isValid()_**
<br>
Indicates if the current tree is valid.

**Static functions**
**_buildTree(str, bbTags)_**
<br>
Builds a tree from the given string using the given BB tags.

**_buildTreeFromTokens(rootTree, tokens, currentTag)_**
<br>
Creates a new parse tree from the given tokens.
<br>
Parameter descriptions:
* rootTree: The root tree.
* tokens: The tokens to build from.
* currentTag: The current tag being parsed.

## Token
Represents a token.

**Methods**
<br>
_**constructor(tokenType, content, tagAttributes, tagStr)**_
<br>
Parameter description:
* content: The text content for the token (if text token).
* tokenType: The type of the token (Text, StartTag, EndTag).
* tagAttributes: The attributes for the tag (if start tag).
* tagStr: The string representation of the tag (if start tag).

**_equals(token)_**
<br>
Determines if the given token equals the current.

## Tokenizer
Represents a tokenizer.

**Methods**
<br>
**_constructor(bbTags)_**
<br>
Creates a new tokenizer using the given tags.

_**tokenizeString(str)**_
<br>
Tokenizes the given string.