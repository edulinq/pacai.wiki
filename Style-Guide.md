## Pacman Style Guide

The Pacman AI project (pacai) uses, in general, the [PEP-8 style guide](https://www.python.org/dev/peps/pep-0008/).
Below are a few points on which our style differs from PEP-8.

### Line length is limited to 100 characters.
PEP-8 recommends a limit of 72, but most displays/setups will have more than enough room for 100.

### Use spaces around the default argument equals.
The equals operator in a default argument should have spaces around it.
This matches the expectation for equal signs in other contexts (as well as almost any other binary operator).

Good:
```
def doStuff(actuallyDoIt = True):
```

Bad:
```
def doStuff(actuallyDoIt=True):
```

### Casing
Use CamelCase for class names and mixedCase for function/variable names.

### Separate functions/classes with a single space
PEP-8 suggests two blank lines between top-level classes and functions.
We don't believe this is necessary and is inconsistent with non-top-level classes/functions.

Good:
```
def func1():
    pass

def func2():
    pass
```

Bad:
```
def func1():
    pass


def func2():
    pass
```

### Indent continuation lines by two levels
If you have to break a line, indent the continuation lines by two levels.
Don't try to align columns.

Good:
```
print("Python", ("Hello",
        "World"))
```

Bad:
```
print("Python", ("Hello",
      "World"))
```