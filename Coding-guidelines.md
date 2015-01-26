```This page is not entirely finished and will likely evolve over the time```

Our coding guidelines is a mix between the [Qt coding conventions]() and the python [PEP8 guidlines]().

Basically we follow the Qt naming convention (camalCase) but follow the PEP8 guidelines for whitespaces and indentation. For example there should not be any whitespace arround the parenthesis of an ``if`` statement, the continuation indent is the same as the regular indent, we use an underscore to denote private variables (not required if the private variable name does not clash with a public method),...

We also follow the next rules:
- Documentation should be written in the headers, not in the source files!
- There should never be more than one blank line!
- Text cannot exceed column 79
- There should be a separation mark between method implementations (in the source files):

```cpp
//---------------------------------------------------------
void methodA()
{
}

//---------------------------------------------------------
void methodB()
{
}
```


As a rule of thumb, **we try to keep it simple and minimalist**.

#### [[Next: Contributing >>|contributing]]