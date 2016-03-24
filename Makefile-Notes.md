Notes on using GNU `make` and how it works.

### Default First Target

`make` will try and compile the first target in the file. If below is the entire `Makefile` and you call `make` from the command line, `main.o` will be the first one to built.

```
main.o : main.c defs.h
        cc -c main.c
kbd.o : kbd.c defs.h command.h
        cc -c kbd.c
```

### Variables

Have a `objects` variable to hold all targets.

```
objects = main.o kbd.o command.o
# Use variables with the dollar sign
edit : $(objects)
        cc -o edit $(objects)
...
main.o : ...
kbd.o : ...
command.o : ...
```