Introduction

[Quadruples](https://www.tpointtech.com/quadruples) are an important intermediate code representation technique used in compiler design. They help represent three-address code (TAC) in a structured format that makes it easier for a compiler to perform code optimization and generate machine code.


A quadruple consists of four fields: operator, argument 1, argument 2, and result. Each instruction represents an individual operation performed during the compilation process.

Quadruples are mainly used during the intermediate code generation phase of a compiler. In this tutorial, we will learn about quadruples, their structure, working, examples, advantages, disadvantages, and differences from other intermediate code representations.

What Are Quadruples in Compiler Design?

A quadruple is a data structure used to represent three-address code in compiler design. It consists of four fields that describe an operation, its operands, and the result.

The four fields of a quadruple are:

1. Operator (op): Specifies the operation to be performed, such as addition, subtraction, multiplication, or division.
2. Argument 1 (arg1): Represents the first operand of the operation.
3. Argument 2 (arg2): Represents the second operand of the operation.
4. Result: Stores the result of the operation.

A quadruple is generally represented in the following format:

(op, arg1, arg2, result)


For example, consider the following three-address statement:
t1 = a + b


Its quadruple representation is:
(+, a, b, t1)


Here, + is the operator, a and b are the operands, and t1 stores the result.

Structure of Quadruples

A quadruple contains four fields, each having a specific purpose in representing an intermediate code instruction.

1. Operator (op)

The operator field specifies the operation that needs to be performed. Common operators include addition (+), subtraction (-), multiplication (*), division (/), and assignment (=).

2. Argument 1 (arg1)

This field represents the first operand used in the operation. It can be a variable, constant, or temporary variable.

3. Argument 2 (arg2)

This field represents the second operand used in the operation. For unary operations, this field may remain empty.

4. Result

The result field stores the output of the operation. It generally contains a variable or temporary variable.
How Do Quadruples Work?
Quadruples work by dividing a complex expression into smaller instructions. Each instruction is represented using four fields.

For example, consider the expression:

x = (a + b) * (c - d)


The compiler breaks this expression into smaller operations.

Step 1: Generate Three-Address Code

t1 = a + b
t2 = c - d
t3 = t1 * t2
x = t3


Step 2: Convert Three-Address Code into Quadruples

(+, a, b, t1)
(-, c, d, t2)
(*, t1, t2, t3)
(=, t3, -, x)


Step 3: Understand the Execution

- The first instruction adds a and b and stores the result in t1.
- The second instruction subtracts d from c and stores the result in t2.
- The third instruction multiplies t1 and t2 and stores the result in t3.
- The fourth instruction assigns the value of t3 to x.

Thus, quadruple representation breaks a complex expression into simple instructions that are easier to process.

Example of Quadruples in Compiler Design

Let's understand another example of quadruple representation.

Given Expression:
a = b + c * d


According to operator precedence, multiplication is performed before addition.

Step 1: Generate Three-Address Code

t1 = c * d
t2 = b + t1
a = t2


Step 2: Generate Quadruple Representation

(*, c, d, t1)
(+, b, t1, t2)
(=, t2, -, a)


Explanation:

- First, c is multiplied by d, and the result is stored in t1.
- Next, b is added to t1, and the result is stored in t2.
- Finally, the value of t2 is assigned to a.
Therefore, the expression is represented using three quadruple instructions.
Representation of Different Operations Using Quadruples
Different operations can be represented using the four fields of a quadruple.

1. Addition

Three-address code:

t1 = a + b


Quadruple:
(+, a, b, t1)


2. Subtraction

Three-address code:
t2 = a - b


Quadruple:

(-, a, b, t2)


3. Multiplication

Three-address code:

t3 = a * b


Quadruple:

(*, a, b, t3)


4. Division

Three-address code:
t4 = a / b


Quadruple:
(/, a, b, t4)


5. Assignment

Three-address code:
x = t1


Quadruple:

(=, t1, -, x)


In unary operations, such as negation, the second argument field may remain empty because only one operand is required.

Advantages of Quadruples

The following are the major advantages of using quadruples in compiler design:

1. Easy to Understand: Quadruples provide a structured representation of intermediate code using four clearly defined fields.
2. Easy Code Optimization: Temporary variables make it easier to identify and modify individual operations during optimization.
3. Independent Results: Each instruction explicitly stores its result, making references to intermediate values straightforward.
4. Easy Code Generation: Quadruples simplify the process of translating intermediate code into machine-level instructions.
5. Supports Code Reordering: Instructions can be moved during optimization without changing the names used to reference their results, provided dependencies are preserved.
6. Simplifies Debugging: Individual operations can be examined separately to identify errors in intermediate code.

Disadvantages of Quadruples

Despite their advantages, quadruples also have some limitations:

1. More Storage Required: Each instruction contains four fields, which may require additional memory.
2. Temporary Variables: They often require additional temporary variables to store intermediate results.
3. Symbol Table Management: Compiler-generated temporary variables may need to be maintained in the symbol table.
4. Memory Overhead: Large programs with many intermediate instructions can produce large quadruple representations.

Difference Between Quadruples, Triples, and Indirect Triples

Quadruples, triples, and indirect triples are three common methods of representing three-address code in compiler design.

1. Quadruples

Each instruction contains four fields: operator, argument 1, argument 2, and result. The result is stored explicitly in a temporary variable or another variable.

2. Triples

Each instruction contains three fields: operator, argument 1, and argument 2. The result is identified by the position of the instruction rather than a separate result field.

3. Indirect Triples

This representation uses triple instructions along with a separate list of pointers that determines their execution order. It makes rearranging instructions easier because the pointer list can be modified without changing the triple instructions themselves.

Applications of Quadruples

Quadruples are used in several areas of compiler design and programming language processing.
- Intermediate Code Generation: Used to represent three-address code in a structured format.
- Code Optimization: Helps identify operations and intermediate results for optimization.
- Machine Code Generation: Provides an intermediate representation that can be translated into target instructions.
- Compiler Construction: Helps compiler developers organize and process program instructions.
- Expression Evaluation: Represents arithmetic and logical expressions as individual operations.
- Program Translation: Supports the conversion of high-level programming language statements into lower-level representations.

Conclusion

Quadruples are an important intermediate code representation technique in compiler design. They represent three-address code using four fields: operator, argument 1, argument 2, and result.

This representation makes compiler instructions easier to understand, organize, optimize, and translate into machine code. Although quadruples require additional storage because of their four-field structure and temporary variables, their explicit result references make instruction management easier.

Understanding quadruples, their workings, examples, and differences from triples and indirect triples provides a strong foundation for learning intermediate code generation in compiler design.