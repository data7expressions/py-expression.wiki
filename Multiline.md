You can write several lines of expressions using how to separate the semicolon 

Example:
```python
from py_expression.core import Exp
exp = Exp()
text='a=4; '\
     'b=a+2; '\
     'output=a*b; ' 
expression = exp.parse(text)
context = {}
expression.eval(context)
print(context['output'])                         
```
Result:
```bash
24
```