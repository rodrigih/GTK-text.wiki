Here's the compilation script:

```
gcc `pkg-config --cflags gtk+-3.0` -o TextEditor main.cpp `pkg-config --libs gtk+-3.0`

```

gcc is the GNU Compiler Collection. It compiles the C++ code into an executable byte program.

The "-o TextEditor" means "output to an executable named TextEditor"

The sections enclosed in backquotes ( ` ) tells the terminal "evaluate whatever this returns and put it here". 

You'll notice that pkg-config is this little Linux tool for searching library stuff. Since everybody's Linux has different programs/packages in different directories, pkg-config helps find that.
http://people.freedesktop.org/~dbn/pkg-config-guide.html

```
`pkg-config --cflags gtk+-3.0`
```
will return something like
``` 
/usr/include/gtk+-3.0
/usr/include/gtk/
```

and 

```
`pkg-config --libs gtk+-3.0`
```
will return something like
```
-libgtk -libc -libgnu -libfoo -libbar -lsomeOtherLibrary
```

So the resulting command will be something like
```
gcc /usr/include/gtk+-3.0 /usr/include/gtk/ -o TextEditor main.cpp -libgtk -libc -libgnu -libfoo -libbar -lsomeOtherLibrary
```

I *think* they put the library paths before the main.cpp because that way the compiler loads the dependencies first, before loading the source files. I'm not sure if the order of all these arguments matter. When we get to more source files besides "main.cpp", we'll be substituting with something like "*.h *.cpp" or we may have to list them in a certain way. These are just things to consider.