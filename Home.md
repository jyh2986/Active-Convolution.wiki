# Active Convolution

This repository contains the tensorflow implementation for the paper [Active Convolution: Learning the Shape of Convolution for Image Classification](http://arxiv.org/abs/1703.09076). 

The code is based on [Caffe](https://github.com/BVLC/caffe) and [CUDNN](https://developer.nvidia.com/cuDNN)(v5 or newer)






## Validate Code

define TEST_ACONV_FAST_ENV macro in aconv_fast_layer.hpp

\> make test

\> ./build/test/test_aconv_fast_layer.testbin

You should pass all tests.

Before start, don't forget to undefine TEST_ACONV_FAST_ENV macro and make again.


## Training

4 parameters

0 : weight
1 : bias
2 : x-positions of synapse
3 : y-positions of synapse

You can define arbitary initial positions by editing aconv_fast_layer.cpp


## Example



| Network  | CIFAR-10(\%) | CIFAR-100(\%) 
|:-------|:-----:|:-------:|
| baseline | 8.01 | 27.85 |
| ACU      | 7.33 | 27.11 |
| Improvement | <b>+0.68</b> | <b>+0.74</b> |

<img src=https://github.com/jyh2986/Active-Convolution/blob/publish_ACU/models/ACU/plain.gif width=30%>


You can draw learned position by using ipython script(models/ACU/net_view.ipynb)





