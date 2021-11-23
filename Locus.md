# Locus

Locus is the language for optimization spaces.  
If you like `vim`, use the syntax highlighting [from here](Locus highlight in VIM).


### Introduction

Locus is a dynamically typed language.
All the statements need to end with a semi-colong (`;`).
Comments can be added following a hash sign `#`.

Each annotated code region on source file may have a 
`CodeReg` on the Locus file.

The `CodeReg` syntax includes a _name_ that should match one of the annotated regions 
of the source code, and block of commands surrounded by curly braces.
Example:
```
CodeReg loopA {
    <transformation A>;
    <trasnformation B>;
    ...
}
```

`OptSeq` can also be created and used in different `CodeReg` to avoid code duplication.
Differently from `CodeReg`, it accepts arguments and may return values.
Example:
```
OptSeq Tiling3D (a, b) {
     <transformation K>(a);
     <transformation H>(b);
     return "3D";
}
```

Each block of code surrounded by curly braces has its own scope.
Each scope have access to variables defined in all parents scope.
The topmost scope (global scope) is the oldest ancestor of all scopes.
The `CodeReg` and `OptSeq` scope also have access to the global scope.
In the global scope control-flow statements can be used.


### Search

The search has parameters of how to run the original and the variants generated.
The {`run`, `build`}`cmd` are used to build and run the variants.
If the measure original is True but specific commands {`run`,`build`}`orig` are not provided the 
the commands {`run`, `build`}`cmd` are used to build and run the original. 
Check command is executed after the execution of each variant and can be used to validate the execution.

    Search {
      prebuildcmd = "";
      measureorig = False;
      buildcmd = "make clean; make jacobi1dimper.ice";
      runcmd = "./jacobi1dimper.ice";
      buildorig = "make clean; make orig;"
      runorig = "./jacobi1dimper 2> <file a>";
      checkcmd = "diff <file a> <file b>"
    } 


#### Current *Search Block* semantics:  
The Search block must contain only the statements that assign values to the variables: prebuildcmd, measureorig, buildcmd, runcmd, buildorig, runorig, checkcmd.
 
* measureorig only accepts True or False. All the others may refer to variables defined in the global scope.
* prebuildcmd, runorig, buildorig cannot refer to any search variable. These are run before the search starts.
* buildcmd, runcmd may refer to search variables.

Flow-control statements are to be used in the global scope, but i need to check the grammar. Besides, I don’t think the interpreter runs the global scope before running the CodeRegs and OptSeqs (Needs to fix that!).
Therefore, the statements inside the Search block can access variables to build their commands, but all
the logic must be done on the global scope. 

When `measureorig` is `True`, the statements  {`run`,`build`}`orig` are evaluated (and if they don't exist, the {`run`, `build`}`cmd` needs to be evaluated) before the search process starts, so they should not 
depend on any search construct. During the search process, for each variant assessed the 
{`run`, `build`}`cmd` are evaluated. Therefore, these may use search constructs.

### Search Initial Configuration

Initial configurations for the search can be determined by assigning values to each search variables.
Paramater `--initseed` must also be used.
This initial configuration is useful to guide the search as preliminary results have shown that 
in searches whose initial variant is very slow the final result was much worse than
in searches whose initial variant performed better. 

The semantics are the following:

* optional statements are assumed to be executed;
* ranges of values have an extra parameter, namely *init*, to provide the value;
* the first value of `enum` is used;
* the first block of each OR block is used;
* the first statement of each OR statement is u sed.

### CodeReg and OptSeq types/structures

(Empty)

### Search Variables

The `init` values are optional.

* `enum`: pick one element in a list, `enum(a,b,c)`.
* `poweroftwo`: input is `start .. end .. step[, init=val]`. It will generate a list of a number between start and end that has apart in step.
* `integer`: input is `start .. end .. step[, init=val]`. 
* `permutation`: input is list or list variable, `permutation([1,2,3]\[, init=[3,2,1]\])`. It will generate all the permutations of the items in list.

### Built-in Functions 

* seq: generate a sequence of numbers and return a `ListMaker`. A list from min to max-1 will be generated.  
Syntax: `seq(min,max[,step])`. 
* len: gets the length of the list.
* str: converts a variable or number and returns string.
* int: converts a string or number object and return base 10 number.  
Example: `int("2048");`
* getenv: receives a string denoting the name of the environment variable and returns a string that denotes the value of the environment variable key if it exists otherwise returns the default value. For `bash`, make sure `export` is used to create the env var.  
Syntax: `getenv(key, default=None)`  
Examples:
    * `getenv("ICELOCUS_COMP");` 
    * `getenv("ICELOCUS_COMP", default="gcc");`
    * `getenv("ICELOCUS_COMP", "gcc");`
    * `getenv("ICELOCUS_DIM", default=16);` 
* print: `print` the string in the stdout.
* list: it can created by using `[]`.  
Supports addition of elements (e.g., `l1 = []; l2 = l1 + [10,20]`).

### Environment Variables and Directories

Locus saves information in 2 directions:

* `./locus.db/<hostname>.db`: contains the database with all the information about the empirical search.
* `.locus/run-**********`: default directory created to save information and files (e.g., Locus program to generate the best variant) of each Locus execution; can be customized by environmental variable (see below). 

Environment Variables:

* `ICELOCUS_RUNDIRPATH`: user defined path where Locus saves information about the Locus execution.

### Example

```
#comp="gcc";
comp=enum("icc","gcc");
bld="make CC="+comp;


Search {
        prebuildcmd = "";
        measureorig = True;
        buildcmd = bld+" clean matmul.ice";
        runcmd = "./matmul.ice 2> output_matmul_10th.txt";
        buildorig = bld+" orig";
        runorig = "./orig 2> /dev/null";
#       checkcmd = "diff -q output_matmul_10th.txt /home/tteixei2/pluto-pet/pluto/examples/matmul/pluto-orig-answer-matmul.txt";
        #checkcmd = "diff -q output_matmul_10th.txt /home/thiago/Documents/pluto-pet/pluto/examples/matmul/pluto-orig-answer-matmul.txt";
}

CodeReg matmul {
        perm = permutation([0,1,2], init=[0,2,1]);
        #RoseUiuc.Interchange(order="0,2,1");
        RoseUiuc.Interchange(order=perm);
        tileI = poweroftwo(2 .. 512, init=128); #128
        tileK = poweroftwo(2 .. 512, init=128); #128
        tileJ = poweroftwo(2 .. 512, init=256); #256
        Pips.Tiling(loop="0", factor=[tileI, tileK, tileJ]);
        tileI_2 = poweroftwo(2 .. tileI);#8
        tileK_2 = poweroftwo(2 .. tileK);#8
        tileJ_2 = poweroftwo(2 .. tileJ);#128
        Pips.Tiling(loop="0.0.0.0", factor=[tileI_2, tileK_2, tileJ_2]);
#       Pips.HorizontalUnrolling(loop="0.0.0.0", factor=4);
#       unrj = poweroftwo(2 .. 32);
#       *Pips.Unroll(loop="0.0.0.0.0.0", factor=unrj);
#       OpenMP.OMPFor(loop="0.0",schedule="static", chunk=1, clauses="private(i,i_t,j,j_t)");
#       { 
#               OpenMP.OMPFor(loop="0", schedule="static", chunk=1, clauses="private(i,i_t,j,j_t)");
#       } 
#       OR {
                sche = enum("static","dynamic");
                chu = integer(1 .. 32);
                OpenMP.OMPFor(loop="0", schedule=sche, chunk=chu, clauses="private(i_t, k_t, j_t,i_t_t, k_t_t ,j_t_t, i, k,j)");
#       }
}

```