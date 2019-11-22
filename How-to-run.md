## Run YASPL compiler from Intellij
1. Import the project as Maven project
2. Install the dependecies
3. Run the **jflex:generate** task
4. Run the **cup:generate** task

### Run configuration
1. Click "Run/Debug configuration"
2. Set "Main class" as com.cicciotecchio.yaspl.cli.Cli
3. The "Program arguments" are [options] [pathemsdk] <source.yaspl>

### Options
The options are:
- `-ast` generate the abstract syntax tree in xml format
- `-scope` generate a log file whit the scope declared in your yaspl program
- `-enrich` generate the abstract syntax tree with the type of node in xml format
- `-js` generate a JavaScript program equivalent to your Yaspl program, if you want to use this option you need to download and install [emsdk](https://emscripten.org/docs/getting_started/downloads.html) 
- `[pathemsdk]` specify the absolute path of emsdk, you need to do that if you have selected the `-js`option
This is yaspl compiler, you can use it with **bash**.  
To run it you need to do the following command:

## Run YASPL compiler from jar
```bash
java -jar yaspl3cc.jar [options] [pathemsdk] <source.yaspl>
```
