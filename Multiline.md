You can write several lines of expressions using how to separate the semicolon 

## Multiline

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

## Initialize

Example:
```python
from py_expression.core import Exp
exp = Exp()
text = ('rectangle = {"x":50,"y":50,"width":80,"height":60}; '
        'sleepSecs = 1;'
        'source=nvl(source,"data/source.jpg");')
expression = exp.parse(text)
context = {}
expression.eval(context)
print(context['rectangle']['x'])                         
```
Result:
```bash
50
```
