- [Naming](#naming)
- [Ordering](#ordering)
- [Readability](#readability)
- [Maintainability](#maintainability)
- [Layout](#layout)

# Naming
- Types and namespaces: UpperCamelCase
- Interfaces: IUpperCamelCase
- Type parameters: TUpperCamelCase
- Methods, properties and events: UpperCamelCase
- Local variables: lowerCamelCase
- Local constants: lowerCamelCase
- Parameters: lowerCamelCase
- Non-private fields: UpperCamelCase
- Private instance fields: lowerCamelCase
- Private static fields: lowerCamelCase
- Non-private constant fields: UpperCamelCase
- Private constant fields: UpperCamelCase
- Non-private static readonly fields: UpperCamelCase
- Private static readonly fields: UpperCamelCase
- Enum members: UpperCamelCase
- Local functions: UpperCamelCase
- Other: UpperCamelCase

# Ordering
1. Constant Fields
2. Fields
3. Constructors
4. Delegates
5. Events
6. Enums
7. Interfaces
8. Properties
9. Indexers
10. Methods
11. Structs
12. Classes

### Within those:
1. public
2. internal
3. protected internal
4. protected
5. private

### Within those:
1. static
2. non-static

### Within those:
1. readonly
2. non-readonly

# Readability
- Do not prefix calls with base unless a local implementation exists.
- Query expression clauses must either all be on one line or each on separate lines.
- Query clause must begin on a new line if the previous clause spans multiple lines.
- Query clauses spanning multiple lines must begin on a new line.
- Code must not contain multiple statements on one line.
- Block statements must not contain comments between the header and opening curly bracket.
- Opening parentheses should be on the declaration line.
- Closing parentheses should be on same line as last parameter.
- Comma must be on same line as previous parameter.
- Parameters must either all be on the same line or all on a new line.
- A single parameter must not span multiple lines.
- Use string.Empty for empty strings, not "".
- Do not use regions.

# Maintainability
- Don't use unnecessary parentheses.
- Explicitly define access modifier for all elements.
- All fields should be private. Properties should be used to give public access.
- Files can only contain one class (except event-related classes).
- Files can only contain one namespace.
- Explicitly declare precedence on arithmetic expressions.
- Explicitly declare precedence on conditional expressions.

# Layout
- Multi-line statements must have their curly braces on their own lines.
- Statements and elements with an opening and closing curly bracket must not be on a single line.
- Statements must always have surrounding curly brackets.
- Property accessors must either all be on one line or all on multiple lines.
- Do not follow opening curly brackets with a blank line.
- Do not follow documentation headers with a blank line.
- Do not use multiple blank lines in a row.
- Do not precede an opening or closing curly bracket with a blank line.
- Do not separate chained statements (try/catch, if/else, etc.) with a blank line.
- Do not precede while of do-while statement with a blank line.
- Do not follow single line comments with a blank line.
- A documentation header must be preceded by a blank line, unless it is the first item in its scope.
- A single line comment must be preceded by a blank line, unless it is the first item in its scope.
- Elements must be separated by a blank line.
- Code must not have blank lines at the beginning or end of the file.