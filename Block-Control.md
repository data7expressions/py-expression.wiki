

## If
```python
from py_expression.core import Exp
exp = Exp()

context = {}
exp.solve(('if(1==2){'
           '    output=2'
           '}else {'
           '    output=3'
           '}'),context)

print(context['output'])
```
result:
```
3
```

## While
```python
from py_expression.core import Exp
exp = Exp()

context = {}
exp.solve(('i=0;'
           'while(i<=6){'
           '  output=i*2;'
           '  i=i+1;'
           '}'),context)

print(context['output'])
```
result:
```
12
```


