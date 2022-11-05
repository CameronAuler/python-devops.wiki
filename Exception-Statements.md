Never use . . .

```
try:
    print('this is just a test string, any code can go here')
except:
    pass
```
If there are errors the code will not return the error and will simply pass over it leading to a debugging nightmare.


```
lst = [1, 2, 3]

try:
    lst[1.1] = 2
except ValueException:
    print('there was a ValueException Error')
```