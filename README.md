# PythonSubset Parser - Deliverable 2

A custom ANTLR4-based parser for a subset of the Python programming language.

## Overview

This project implements a lexer and parser for a simplified Python-like language using ANTLR4. The grammar supports basic Python constructs including assignments, arithmetic operations, control flow statements, and loops.

## Supported Language Features

### Deliverable 1
- **Variable assignments**: `assign1 = "20"`, `assign2 = 123`, `assign3 = 1.23`
- **Arithmetic operations**: `+`, `-`, `*`, `/`, `%`
- **Compound assignments**: `+=`, `-=`, `*=`, `/=`
- **Data types**: integers, floats, strings, booleans, arrays
- **Array literals**: `[1, 2, 3, 4, 5]`, `['a', 'b', 'c']`

### Deliverable 2
- **If statements**: `if condition:`
- **Elif statements**: `elif condition:`
- **Else statements**: `else:`
- **Comparison operators**: `>`, `<`, `>=`, `<=`, `==`, `!=`
- **Logical operators**: `and`, `or`, `not`
- **Parenthesized expressions**: `(not flag) and var3 > 10`

### Deliverable 3
- **While loops**: `while condition:` and `while(condition):`
- **For loops**: `for item in collection:` and `for i in range(start, end):`
- **Single-line comments**: `# comment`
- **Multi-line comments**: `''' comment '''`
- **Nested control structures**: if/elif/else inside loops, loops inside conditionals
- **Unary operators**: `-1`, `+5`

## Files

- `PythonSubset.g4` - ANTLR4 grammar definition
- `PythonSubsetLexer.py` - Generated lexer
- `PythonSubsetParser.py` - Generated parser
- `PythonSubsetListener.py` - Generated parse tree listener
- `parse_and_visualize.py` - Script to parse input and generate parse tree visualization
- `project_deliverable_3.py` - Sample Python subset code for testing

## Usage

### Prerequisites
- Python 3
- ANTLR4 runtime for Python (`pip install antlr4-python3-runtime`)
- Graphviz (for parse tree visualization)

### Regenerating Parser Files
```bash
antlr4 -Dlanguage=Python3 PythonSubset.g4
```

### Running the Parser
```bash
python3 parse_and_visualize.py
```

This will:
1. Parse the input file
2. Display the parse tree in text format
3. Generate a `parse_tree.png` visualization

### Viewing the Parse Tree
```bash
open parse_tree.png
```

## Test Input

The parser successfully handles the following Python subset code:

```python
assign1 = "20"
assign2 = 123
assign3 = 1.23
assign4 = assign1
arith_op1 = 1 + 2
arith_op2 = 13 - 3
arith_op3 = 10 / arith_op1
# Deliverable 1
arith_op4 = 4.2 * 10
arith_op5 = arith_op1 % arith_op2
arith_op1 += arith_op2
arith_op2 -= arith_op3
arith_op3 *= arith_op4
arith_op4 /= arith_op5
array1 = [1, 2, 3, 4, 5]
array2 = ['a', 'b', 'c']
array3 = [1.6, 2.7, 3.8, 4.9, 5.0]
var1 = 10
var2 = var1/2 + 5
var3 = var2 % 2
var4 = 1
flag = True
assign1 = ""
# Deliverable 2
if var1 > var2:
    arith_op1 = 1 + 2
    assign1 = "text data"
if var1 <= var2 and var3 == var4:
    arith_op1 = 1 + 2
    assign1 = "text data"
else:
    arith_op4 = 4.2 * 10
    arith_op3 *= arith_op4
data = 0
if var1 != var2 or var3 >= var4:
    flag = True
elif (not flag) and var3 > 10:
    flag = False
else:
    data = -1
# Deliverable 3
## comment test 1
'''
comment test 2
adding more comments
and more...
'''
while data > 0 or data != 0:
    data = data - 1
    if True:
        a = "This is the weirdest code I have ever written"
for data in array1:
    if data < 0:
        while(data != 0):
            b = "This code doesn't make any sense"
            data = data + 1
    elif data > 0:
        while(data != 0):
            c = "I feel like I have no purpose..."
            data = data - 1
for i in range(0,5):
    data = data * 2
    data = data - 1
''' I need help, this code shouldn't even exist '''
while True:
    data = 30
    data = data - 1
```

## Grammar Highlights

### Program Structure
```antlr
program
    : (statement NEWLINE | NEWLINE)* statement? EOF
    ;
```
The grammar allows files to end with or without a trailing newline.

### Expression Precedence (lowest to highest)
1. `or` - Logical OR
2. `and` - Logical AND
3. `not` - Logical NOT
4. Comparison operators (`==`, `!=`, `>`, `<`, `>=`, `<=`)
5. Addition/Subtraction (`+`, `-`)
6. Multiplication/Division/Modulo (`*`, `/`, `%`)
7. Unary operators (`+`, `-`)
8. Primary expressions (literals, identifiers, parenthesized expressions)

## Author

Project Deliverable 3 - Python Subset Parser
