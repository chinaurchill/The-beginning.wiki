# Python for Data Analysis
import convention throughout the book: 

``` python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
import statsmodels as sm
```

## Generator
``` python
def squares(n=10):
  print('Generating squares from 1 to {0}'.format(n**2))
  for i in range(1,n+1):
    yield i ** 2
```
When the above method is called, no code is immediately executed: 
``` python
In [186]: gen = squares()
In [187]: gen
Out[187]: <generator object squares at 0x7fbbd5ab4570>
```
It is not until you requiest elements from the generator that it begins excuting its code:
``` python
In [188]: for x in gen:
  .....: print(x, end=' ')
Generating squares from 1 to 100
1 4 9 16 25 36 49 64 81 100
```
