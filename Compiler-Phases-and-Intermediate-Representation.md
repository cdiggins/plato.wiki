The Plato compiler has multiple passes and intermediate representations. 

1. `ParserInput` - wraps the source code strings with a line/column lookup table. 
1. `ParserNode` - A linked list of structures with labels and indexes into source created by specific rules in grammar. 
1. `ParserTreeNode` - A tree of parser nodes generated from the list of `ParserNode` structures.
1. `CstNode` - A set of strongly typed structures representing the Concrete Syntax Tree auto-generated from the grammar . 
1. `AstNode` - An Abstract Syntax Tree which represent the syntax in generic and simplified format.
1. `Symbol` - First level representation of semantics, created during name resolution. Does not resolve overloaded functions.    