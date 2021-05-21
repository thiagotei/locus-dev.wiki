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