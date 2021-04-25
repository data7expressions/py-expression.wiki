Add enum and use
```python
from py_expression.core import Exp
exp = Exp()

exp.addEnum('ColorConversion',{"BGR2GRAY":6
                             ,"BGR2HSV":40
                             ,"BGR2RGB":4
                             ,"GRAY2BGR":8
                             ,"HSV2BGR":54
                             ,"HSV2RGB":55
                             ,"RGB2GRAY":7
                             ,"RGB2HSV":41})

print(exp.solve('ColorConversion.GRAY2BGR'))                             
```

| example                    | result
|:-------------              | :----------
| 'ColorConversion.GRAY2BGR' | 8 