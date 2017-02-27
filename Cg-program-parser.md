## Why to parse Cg?
Shader language is platform dependent and to overcome this issue an intermediate shader language should be used. Cg is a high-level shading language developed by Nvidia for programming vertex and pixel shaders. Shader parser takes a Cg program source code as an input and outputs an AST that represents program code. A resulting AST can be used for shader validation and platform-specific shader code generation.

## An AST overview

AST is built from the following list of nodes:
- **Program** is a root node of a produced AST that contains a list of **Declaration** nodes.
- **Declaration** is building block of a **Program**.
- **Structure** defines a structure declaration.
- **Function** defines a function declaration.
- **Variable** defines a variable declaration or a structure field.
- **Type** stores a type info of a **Variable** or a function return type.
- **Semantic** defines an input semantic for a **Variable**
- **Statement** is a building block of a function body. Statement is an expression, if/else, while, for or a list of statements.
- **Expression** is a mathematical expression, a single term or a function call.
- **Operator** is a building block of expression.
- **Identifier** defines a variable, structure or function name.
- **FunctionCall** defines a function call used by an expression.
- **ConstantTerm** is an expression AST leaf node that points to a constant value.
- **VariableTerm** is an expression AST leaf node that points to a variable or a member.

## AST node definitions

All nodes are subclasses of the abstract *Ast* class.

---
**Program** is a list of **Declaration** items:

```cpp
struct Program : public Ast
{
    List<Declaration*> declarations;
};
```
---
**Declaration** is a **Structure**, **Function** or **Variable**:
```cpp
struct Structure : public Declaration
{
    ...
};

struct Function : public Declaration
{
    ...
};

struct Variable : public Declaration
{
    ...
};
```
---
**Variable** stores an **Identifier**, **Type**, optional **Semantic** and optional initializer **Expression**:
```cpp
struct Variable : public Declaration
{
    Identifier*  name;
    Type*        type;
    SemanticType semantic;
    Initializer* initializer; // Can be a NULL pointer
};
```
---
**Function** stores a return **Type**, an **Identifier**, list of **Variable** for arguments and a list of **Statement** for function body and optional output **Semantic**:
```cpp
struct Function : public Declaration
{
    Type*            type;
    Identifier*      name;
    SemanticType     semantic;
    List<Variable*>  arguments;
    Statement*       body;      // Can be a NULL pointer for forward declarations.
};
```
---
**Structure** stores an **Identifier** and a list of **Variable** for each field:
```cpp
struct Structure : public Declaration
{
    Identifier*     name;
    List<Variable*> fields;
};
```
---
**Type** stores a built-in type id and **Identifier**:
```cpp
struct Type : public Ast
{
    Identifier*      name;
    BuiltInType      type;
};
```
---
**Statement** is a **Statement Block**, **Expression** or **Control statement**:
```cpp
struct StatementBlock : public Statement
{
    ...
};

struct Expression : public Statement
{
    ...
};

struct ControlStatement : public Statement
{
    ...
};
```
---
**StatementBlock** is a list of **Statement** items:
```cpp
struct StatementBlock : public Statement
{
    List<Statement*>   statements;
};
```
---
**Expression** can be an **Operator**, a **ConstantTerm**, a **VariableTerm** or a **FunctionCall**. Expression result type and a constantness are provided by a subclass:
```cpp
struct Expression : public Statement
{
    const Type*    type;    // Expression result data type.
    bool           isConst;
};
```
---
**Operator** stores an operation type and one or two **Expression** items (for unary and binary operators). Expression type is evaluated from an operator type and operand types. Operator is always a constant expression except for a member operator `.`, for which the constantness is evaluated from an rhs operand:
```cpp
struct Operator : public Expression
{
    OperatorType type;
    Expression*  lhs;
    Expression*  rhs; // Can be a NULL pointer for unary operators.
};
```
---
 **FunctionCall** stores a function to be called an a list of arguments. Expression type is evaluated from a function return type. Function call is always a constant expression:
```cpp
struct FunctionCall : public Expression
{
    Function*         function;  // An AST pointer of a function being called
    List<Expression*> arguments;
};
```
---
**ConstantTerm** and a **VariableTerm** are atomic building blocks of an expression statement. Constant term is always a constant expression and expression type is the same as a constant value type. Variable term constantness and type are the same as variable being referred:
```cpp
struct ConstantTerm : public Expression
{
    ...
};

struct VariableTerm : public Expression
{
    Identifier*  identifier;
    Variable*    variable;   // Will be NULL for an rhs term of a member access
                             // operator, until the validation phase when an lhs
                             // operand type is known.
};
```
---
**Identifier** stores text:
```cpp
struct Identifier : public Ast
{
    String   text;
};
```

## Identifier resolution
Function call and variable identifiers are resolved at a parse time. Member access identifier resolution is postponed to a validation phase.