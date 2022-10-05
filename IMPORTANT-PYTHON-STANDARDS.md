## Defining The Main Function
When a Python project is run, each file has a dunder(*aka. magic*) functional called `__name__` which is set to the name of the file with the `.py` extension removed except for the file that is directly passed to the interpreter(*The file that you run*).
```
if __name__ == "__main__":
    main()
```

Resources
- [Why you should ALWAYS use `if __name__ == "__main__":`](https://www.youtube.com/watch?v=2JaLQf9JmTA)