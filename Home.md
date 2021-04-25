Py-expression is an extensible expression evaluator and parser.
Besides the operators, functions, variables, objects and arrays that are supported; it is possible to extend it with your own functions, operators, etc.


## Use 

### Exp
Exp is the main class of the library that contains the methods to parse, evaluate, get info of expression, etc . In order to use the library you need to create an instance of this class:

```python
from py_expression.core import Exp
exp = Exp()
```

### Parse

```python
from py_expression.core import Exp
exp = Exp()
operand =exp.parse('a+4')
```

### Eval

```python
from py_expression.core import Exp

exp = Exp()
operand =exp.parse('a+4')
result = exp.eval(operand,{"a":2})
```

```python
from py_expression.core import Exp

exp = Exp()
operand =exp.parse('a+4')
result = operand.eval({"a":2})
```

```python
from py_expression.core import Exp

exp = Exp()
result =exp.parse('a+4').eval({"a":2})
```

### Work with expressions

reuse the parsed expression:
```python
from py_expression.core import Exp

exp = Exp()
op = exp.parse('sin(x)') 
xs=[]
ys=[] 
for x in range(-100,100):
    y=op.eval({"x":x})
    xs.append(x)
    ys.append(y)  
```

create a new expression based on two or more parsed expressions:
```python
from py_expression.core import Exp

exp = Exp()
op1 = exp.parse('a+1')
op2 = exp.parse('b')
op3 = (op1+op2)*(op1-op2) >= (op1*2)

resutl1= op3.eval({"a":1,"b":2})
resutl2= op3.eval({"a":5,"b":9})

print(resutl1)
print(resutl2)
```
 

## Operators
- [Arithmetic](Operators_Arithmetic)
- [Assignment](Operators_Assignment)
- [Comparison](Operators_Comparison)
- [Logical](Operators_Logical)
- [Bitwise](Operators_Bitwise)

## Types
- [Objects](Types_Objects)
- [Arrays](Types_Arrays)
- [Strings](Types_Strings)
- [Enums](Types_Enums)

## Functions
- [Math](Functions_Math)
- [String](Functions_String)
- [Array](Functions_Array)


