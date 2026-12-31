## Welcome To GameShell
> Your JAVA TUI Interpreter
> > For Your CoolVibe Needs
> > > And Debugging Desires

GameShell stores lines of text in a terminal editor. The `:r` command currently
prints the stored lines; it does not execute Java code.

Compile and start the editor from the repository root with a JDK:

```sh
javac -d out src/Main.java
java -cp out Main
```

Type a line and press Enter to add it. Commands:

- `:vw` displays all saved lines.
- `:ed` asks for a zero-based line number, then replaces that line with the
  complete next line of input, including spaces.
- `:r` displays the current lines.
- `:wq` exits. Lines are held in memory and are not written to a file.
