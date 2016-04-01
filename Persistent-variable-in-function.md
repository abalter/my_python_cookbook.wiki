http://stackoverflow.com/a/16214510/188963

```
def foo():
    try:
        foo.counter += 1
    except AttributeError:
        foo.counter = 1
```
