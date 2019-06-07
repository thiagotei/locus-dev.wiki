# Locus

Locus is the language for optimization spaces.  
If you like `vim`, use the syntax highlighting [from here](Locus highlight in VIM).


### Operation Type

The Code Region *operations* must be added to grammar.
This new type include queries and optimizations  to code regions.
So, they can only be called on inning *CoreReg* or *OptSeq* because 
they need an Code Region attached to it.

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

### CodeReg and OptSeq types/structures

(Empty)

### Functions and Search Variables

* enum: pick one element in a list, `enum(a,b,c)`.
* poweroftwo: input is `start..end..step`. It will generate a list of a number between start and end that has apart in step.
* integer: input is `start..end..step`. 
* permutation: input is list or list variable, `permutation([1,2,3])`. It will generate all the permutations of the items in list.
* seq: generate a sequence of numbers and return a `ListMaker`, input is `seq(min,max[,step])`. A list from min to max-1 will be generated.
* len: gets the length of the list.
* str: converts a variable to string. Usually used on `print`.
* print: `print` the string in the stdout.