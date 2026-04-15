To modify project templates to use Groovy instead of .kts, follow these steps. 
1. Open Terminal.
2. Issue the following commands: 

```cd $HOME/.cg/templates> ```

```cp core.cgt core.cgt.backup```

```mkdir work```

```cd work```

```unzip ../core.cgt```

3. Use a text editor like nano or vi (installed separately) to modify the desired templates. See https://pebbletemplates.io/ for documentation. 
4. Issue the following commands:

```zip -9 -X -D -r ../core.cgt.new .```

```cd ..```

``` mv core.cgt.new core.cgt```

5. Close Terminal.

You can now create a project using your modified template. 

Please note: In older releases, the .cg/ directory was .androidide/.
Create a project using your modified template.

### Install vi
To install the vi editor, issue these commands: 

```pkg update```

```pkg install vi```