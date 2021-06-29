# Pips extra info #



### Partial tiling 1 ###

Hi Corinne,

It has been a long time since we talked, and I hope this reaches you
well!
I am trying to tile a loop that performs convolution using Pyps but it
is not working. Is it possible to tile loop ifm and ofm alone?


```
#!C

for (img = 0; img < nImg; ++img) {                                    
  for (ifm = 0; ifm < nIfm; ++ifm) {                                  
    for (ofm = 0; ofm < nOfm; ++ofm) {                                
      for (oj = 0; oj < ofh; ++oj) {                                  
        for (oi = 0; oi < ofw; ++oi) {                                
          ij = oj * stride_h - pad_h;
          ii = oi * stride_w - pad_w;                                  
          input_t[(img * input_img_stride) + (ifm * input_ifm_stride) +
(ij * ifwp) + ii] +=  
          output[(img * output_img_stride) + (ofm * output_ofm_stride)
+ (oj * ofw) + oi] *   
         filter[(ofm * weight_ofm_stride) + (ifm * weight_ifm_stride)];
                     
            }
          } 
        }                                                              
                          
      }
    }
```


Hi Thiago,

To apply partial tiling you should use

the "parallel_loop_tiling" function instead of "loop_tiling".

Property PARTIAL_LOOP_TILING must be set before:

PARTIAL_LOOP_TILING=True

The parallel_loop_tiling function has several options: the tile scanning 
direction and the local tile scanning direction can be selected by the 
user.

TILE_DIRECTION property has 2 options : TS or TP.

TILE_DIRECTION is set to TS when you want to generate a tile scanning 
direction colinear to the partitioning vectors. It is set to TP when the 
hyperplane direction associated to orthogonal directions are used. Its 
default value is TP.

LOCAL_TILE_DIRECTION has 3 options: LI, LP, LS

The local elements of each tile are scanned 1) according to the 
partitioning vectors when LOCAL_TILE_DIRECTION  is set LS, 2) using the 
hyperplane direction associated to orthogonal directions if set to LP, 
3) along the original basis when set to LI. Its default value is LI.

Maksim works on the prediction of the best parameters for these options 
based on the computational kernel characteristics. But default settings 
are correct.

Do not hesitate if you need more information.

I hope to have the opportunity to meet you in 2021 !

Best,
Corinne

------------------------

Hi Thiago,

I hope everything is going well for you too.

To avoid these errors, we use the following flags with gcc 7 and 8.
```
  export PIPS_CPP="gcc -std=c99 -E -C -ffreestanding"
  export PIPS_CC="gcc -std=c99 -ffreestanding -c -o /dev/null"
```
Other news from PIPS:

A- The use of Python 3.xxx
B- Improvement of the generated tiled code

A- The use of Python 3.xxx

PIPS/Pyps has been made compatible with Python 3 (3.4+) while retaining compatibility with Python 2 (2.7). Support for older Python
versions (2.5, 2.6) has been dropped.

To install and use PIPS with python 3
------------------------------------------------
1- You can install a new version of PIPS :
 from scratch using setup_pips.sh
```
   $ ./setup_pips.sh --dynamic --pyconf=pythonXX-config [destination [user]]
```
  with XX the Python version you use.

  I choose below to install PIPS, PYPS interface with Python version 3, as an example.
 
  Check that Package python3-dev is installed.
```
  $ ./setup_pips.sh --dynamic --pyconf=python3-config /home/Calvin/ calvin
```
2 -Or update an existing configuration

2.1- Change  $PIPSROOT/pips/makes/config.mk file:

   set/update or add the following variables:
```
  PIPS_ENABLE_PYPS = 1
  PYTHON_CONFIG= python3-config
  PYTHON= python3
```
  After installing PIPS you should find the $prod/pips/lib/pyhton/3/pips directory

2.2- Update $prod/pipsrc.sh file:

  set/update or add the following variable:
``` 
  PYTHONPATH="$prod"/pips/lib/python/3/pips:$PYTHONPATH
```

To execute one test
-------------------------
 - To execute only one specific file, you can add the following line at the beginning of the "file".py to be executed.
   Then this test will work only for python 3
```
     #!/usr/bin/env python3
```    
To execute PYPS validation
----------------------------------
There are several possibilities to validate PYPS benchmarks with a specific version of Python:

 - you can validate using the following command:
```
  $ make PYTHON=python3 validate
```
 - you can select the Python interface validation only
```
  $ make DO_PYPS=1 DO_TEST= DO_TPIPS= PYTHON=python3 validate
```

B- Improvement of the generated tiled code

Following the results of Gabriella's internship on the quality of the generated code afterloop tiling,
I have implemented 2 automatic steps to improve the generated OpenMP code. I'll have to commit them very soon.

- the invariant code motion of loop bound computation outside the loop for the parallel loops
- the limitation of the parallelism in parallel loop nests, keeping only the outermost parallel loop as parallel and the innermost loop as vectorial (instead of generating all the possible parallel loops).

The detection of parallel loops containing "modulo" in computation has not yet been completed.

Best,
- Corinne