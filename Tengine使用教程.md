# Tengine使用教程


- [Tengine使用教程](#tengine使用教程)
    - [Get Started -- 执行SqueezeNet网络](#get-started----执行squeezenet网络)
    - [设置CPU核](#设置cpu核)
    - [设置FP32/FP16/INT8模式](#设置fp32fp16int8模式)
    - [Profile工具](#profile工具)
    - [调用GPU](#调用gpu)
        - [编译Tengine with ACL](#编译tengine-with-acl)
        - [设置GPU FP16模式](#设置gpu-fp16模式)
        - [CPU/GPU异构计算简介](#cpugpu异构计算简介)
    - [Tengine模型格式转换](#tengine模型格式转换)
    <!-- - [Tengine量化工具](#tengine量化工具) -->
    - [Tengine多线程CPU/GPU异构调度执行MobilenetSSD](#tengine多线程CPUGPU异构调度执行MobilenetSSD)
## Get Started -- 执行SqueezeNet网络
安装Tengine参照Tengine安装教程，本章节以ArmV8-linux环境源码编译Tengine为例子。
* 下载Tengine源代码
    ```
    git clone https://github.com/OAID/Tengine.git
    cd Tengine
    ```
* 配置
  ```
  cp makefile.config.example makefile.config
  ```
  Armv8 配置直接使用默认配置即可

* 编译
  ```
  make -j4
  ```
* 测试
  ```
  ./build/test/bin/ben_sqz -r1
  ```
  输出
  ```
  0.2763 - "n02123045 tabby, tabby cat"
  0.2673 - "n02123159 tiger cat"
  0.1766 - "n02119789 kit fox, Vulpes macrotis"
  0.0827 - "n02124075 Egyptian cat"
  0.0777 - "n02085620 Chihuahua"
  --------------------------------------
  ALL TEST DONE
  ```
  测试成功
## 设置CPU核
Tengine设置CPU核有两种方式：
* 通过环境变量设置：
    ```
    export TENGINE_CPU_LIST=0,1,2,…,N
    ```
    * 指定一个CPU核执行，可设置：`export TENGINE_CPU_LIST=0`
    * 指定两个CPU核执行，可设置：`export TENGINE_CPU_LIST=0,1`
    * 指定四个CPU核执行，可设置：`export TENGINE_CPU_LIST=0,1,2,3`
    
    比如RK3399的板子有2A72 + 4A53, A53 的CPU编号为`0,1,2,3`, A72的CPU编号为`4,5`
    * 指定1A72：`export TENGINE_CPU_LIST=4`
    * 指定2A72：`export TENGINE_CPU_LIST=4,5`
    * 指定1A53：`export TENGINE_CPU_LIST=0`
    * 指定4A53：`export TENGINE_CPU_LIST=0,1,2,3`

* 在源码中通过API设置
    ```
    set_working_cpu(const int* cpu_list, int cpu_number)
    ```
    注意: 应该在`init_tengine()`前调用`set_working_cpu` 函数
    
    以下是通过API设置CPU的例子:
    ```
    #include "cpu_device.h"

    int cpu_list_str[]={0,1,2,3};
    set_working_cpu(cpu_list_str,4);

    init_tengine();
    ```
  
## 设置FP32/FP16/INT8模式
Tengine的Kernel模式有3种：FP32, FP16, INT8。

注意：目前支持FP16的CPU为A55/A75/A76。

有两种方式可以设置：
* 通过环境变量设置：
    ```
    export KERNEL_MODE=0     //Float32 mode
    export KERNEL_MODE=1     //Float16 mode
    export KERNEL_MODE=2     //Int8 mode
    ```
* 在源码中通过API设置
    通过设置graph属性`"kernel_mode"`进行设置
    ```
    int set_graph_attr(graph_t graph, const char* attr_name, const void* buf, int size);
    ```
    以下是设置INT8模式的例子:
    ```
    #include "tengine_c_api.h"

    graph_t graph = create_graph(nullptr, "caffe", "sqz.prototxt","sqz.caffemodel);

    int val=2;	// 0 is FP32, 1 is FP16 , 2 is INT8
    set_graph_attr(graph,"kernel_mode",&val,sizeof(val));

    ```
## Profile工具
Tengine使用环境变量 `export PROF_TIME=1`,可以统计各层耗时，并输出网络各层的shape

执行
```
export PROF_TIME=1
./build/tests/bin/bench_sqz -r1
```
得到的profile日志信息为
```

==== ./models/sqz.prototxt: time stats by operator: ====
total time: 88320 us, repeat 2
PER RUN: time 44160 us on 775.50 Mfops, RATE: 17561.03 Mfops
0: Softmax used 184 us (0.21%)
1: Convolution used 75168 us (85.11%)
2: Pooling used 6845 us (7.75%)
3: Concat used 6117 us (6.93%)
4: Dropout used 6 us (0.01%)


  0 [ 12.80% : 5.654 ms ] Node_idx: 90  Convolution      512 x  14 x    14  -> 1000 x  14 x    14        1 x 1 / 1_p0      Mfops: 200.70        Rate: 35498
  1 [ 8.69% : 3.837 ms ] Node_idx:  3   Convolution        3 x 227 x   227  ->   64 x 113 x   113        3 x 3 / 2_p0      Mfops: 44.13 Rate: 11501
  2 [ 6.16% : 2.722 ms ] Node_idx: 12   Convolution       16 x  56 x    56  ->   64 x  56 x    56        3 x 3 / 1_p1      Mfops: 57.80 Rate: 21235
  3 [ 6.14% : 2.712 ms ] Node_idx: 22   Convolution       16 x  56 x    56  ->   64 x  56 x    56        3 x 3 / 1_p1      Mfops: 57.80 Rate: 21314
  4 [ 5.67% : 2.506 ms ] Node_idx: 21   Convolution      128 x  56 x    56  ->   16 x  56 x    56        1 x 1 / 1_p0      Mfops: 12.85 Rate: 5127
  5 [ 4.87% : 2.148 ms ] Node_idx: 33   Convolution       32 x  28 x    28  ->  128 x  28 x    28        3 x 3 / 1_p1      Mfops: 57.80 Rate: 26904
  6 [ 4.86% : 2.145 ms ] Node_idx: 43   Convolution       32 x  28 x    28  ->  128 x  28 x    28        3 x 3 / 1_p1      Mfops: 57.80 Rate: 26941
  7 [ 4.68% : 2.067 ms ] Node_idx: 74   Convolution       64 x  14 x    14  ->  256 x  14 x    14        3 x 3 / 1_p1      Mfops: 57.80 Rate: 27965
  8 [ 4.14% : 1.830 ms ] Node_idx: 84   Convolution       64 x  14 x    14  ->  256 x  14 x    14        3 x 3 / 1_p1      Mfops: 57.80 Rate: 31586
  9 [ 3.42% : 1.510 ms ] Node_idx:  6      Pooling        64 x 113 x   113  ->   64 x  56 x    56          x    /   _
 10 [ 2.94% : 1.298 ms ] Node_idx: 27      Pooling       128 x  56 x    56  ->  128 x  28 x    28          x    /   _
 11 [ 2.90% : 1.280 ms ] Node_idx: 64   Convolution       48 x  14 x    14  ->  192 x  14 x    14        3 x 3 / 1_p1      Mfops: 32.51 Rate: 25402
 12 [ 2.88% : 1.273 ms ] Node_idx: 11   Convolution       64 x  56 x    56  ->   16 x  56 x    56        1 x 1 / 1_p0      Mfops: 6.42  Rate: 5047
 13 [ 2.88% : 1.271 ms ] Node_idx: 42   Convolution      256 x  28 x    28  ->   32 x  28 x    28        1 x 1 / 1_p0      Mfops: 12.85 Rate: 10106
 14 [ 2.85% : 1.258 ms ] Node_idx: 54   Convolution       48 x  14 x    14  ->  192 x  14 x    14        3 x 3 / 1_p1      Mfops: 32.51 Rate: 25846
 15 [ 2.82% : 1.247 ms ] Node_idx: 16       Concat        64 x  56 x    56  ->  128 x  56 x    56          x    /   _
 16 [ 2.13% : 0.941 ms ] Node_idx: 13   Convolution       16 x  56 x    56  ->   64 x  56 x    56        1 x 1 / 1_p0      Mfops: 6.42  Rate: 6825
 17 [ 1.87% : 0.825 ms ] Node_idx: 73   Convolution      384 x  14 x    14  ->   64 x  14 x    14        1 x 1 / 1_p0      Mfops: 9.63  Rate: 11684
 18 [ 1.78% : 0.785 ms ] Node_idx: 83   Convolution      512 x  14 x    14  ->   64 x  14 x    14        1 x 1 / 1_p0      Mfops: 12.85 Rate: 16353
 19 [ 1.74% : 0.768 ms ] Node_idx: 24       Concat        64 x  56 x    56  ->  128 x  56 x    56          x    /   _
 20 [ 1.61% : 0.709 ms ] Node_idx: 23   Convolution       16 x  56 x    56  ->   64 x  56 x    56        1 x 1 / 1_p0      Mfops: 6.42  Rate: 9059
 21 [ 1.47% : 0.647 ms ] Node_idx: 32   Convolution      128 x  28 x    28  ->   32 x  28 x    28        1 x 1 / 1_p0      Mfops: 6.42  Rate: 9919
 22 [ 1.39% : 0.616 ms ] Node_idx: 63   Convolution      384 x  14 x    14  ->   48 x  14 x    14        1 x 1 / 1_p0      Mfops: 7.23  Rate: 11729
 23 [ 1.04% : 0.458 ms ] Node_idx: 34   Convolution       32 x  28 x    28  ->  128 x  28 x    28        1 x 1 / 1_p0      Mfops: 6.42  Rate: 14038
 24 [ 1.03% : 0.454 ms ] Node_idx: 44   Convolution       32 x  28 x    28  ->  128 x  28 x    28        1 x 1 / 1_p0      Mfops: 6.42  Rate: 14131
 25 [ 0.94% : 0.417 ms ] Node_idx: 53   Convolution      256 x  14 x    14  ->   48 x  14 x    14        1 x 1 / 1_p0      Mfops: 4.82  Rate: 11565
 26 [ 0.78% : 0.345 ms ] Node_idx: 48      Pooling       256 x  28 x    28  ->  256 x  14 x    14          x    /   _
 27 [ 0.77% : 0.340 ms ] Node_idx: 45       Concat       128 x  28 x    28  ->  256 x  28 x    28          x    /   _
 28 [ 0.75% : 0.331 ms ] Node_idx: 37       Concat       128 x  28 x    28  ->  256 x  28 x    28          x    /   _
 29 [ 0.68% : 0.299 ms ] Node_idx: 75   Convolution       64 x  14 x    14  ->  256 x  14 x    14        1 x 1 / 1_p0      Mfops: 6.42  Rate: 21516
 30 [ 0.65% : 0.285 ms ] Node_idx: 85   Convolution       64 x  14 x    14  ->  256 x  14 x    14        1 x 1 / 1_p0      Mfops: 6.42  Rate: 22535
 31 [ 0.61% : 0.270 ms ] Node_idx: 91      Pooling      1000 x  14 x    14  -> 1000 x   1 x     1          x    /   _
 32 [ 0.52% : 0.229 ms ] Node_idx: 55   Convolution       48 x  14 x    14  ->  192 x  14 x    14        1 x 1 / 1_p0      Mfops: 3.61  Rate: 15741
 33 [ 0.49% : 0.216 ms ] Node_idx: 65   Convolution       48 x  14 x    14  ->  192 x  14 x    14        1 x 1 / 1_p0      Mfops: 3.61  Rate: 16725
 34 [ 0.26% : 0.116 ms ] Node_idx: 86       Concat       256 x  14 x    14  ->  512 x  14 x    14          x    /   _
 35 [ 0.25% : 0.109 ms ] Node_idx: 78       Concat       256 x  14 x    14  ->  512 x  14 x    14          x    /   _
 36 [ 0.21% : 0.092 ms ] Node_idx: 92      Softmax      1000 x   1 x     1  -> 1000 x   1 x     1          x    /   _
 37 [ 0.17% : 0.075 ms ] Node_idx: 58       Concat       192 x  14 x    14  ->  384 x  14 x    14          x    /   _
 38 [ 0.17% : 0.073 ms ] Node_idx: 68       Concat       192 x  14 x    14  ->  384 x  14 x    14          x    /   _
 39 [ 0.01% : 0.003 ms ] Node_idx: 89      Dropout       512 x  14 x    14  ->  512 x  14 x    14          x    /   _

```
从该日志，我们可得到的信息有：
* 网络计算量：775.50 Mfops
* 网络涉及的算子及耗时占比
    ```
    0: Softmax used 184 us (0.21%)
    1: Convolution used 75168 us (85.11%)
    2: Pooling used 6845 us (7.75%)
    3: Concat used 6117 us (6.93%)
    4: Dropout used 6 us (0.01%)
    ```
* 各层的shape信息，格式为
  ```
  idx [%: time(ms)] Node_idx OP inc x inh x inw -> outc x outh x outw   kh x kw/stride_pad  Mfops Rate 
  ```
  各层排序为各层的耗时占比从高到低排序

## 调用GPU
### 编译Tengine with ACL

Tengine是通过调用Arm Compute Library（ACL）进行GPU加速。

下面以编译armv8 linux环境为例，讲解如何编译ACL, 其他平台的ACL编译请参照ACL官方文档：https://github.com/ARM-software/ComputeLibrary
* 编译ACL:
    ```
    git clone https://github.com/ARM-software/ComputeLibrary.git
    git checkout v18.05
    scons Werror=1 -j4 debug=0 asserts=1 neon=0 opencl=1 embed_kernels=1 os=linux arch=arm64-v8a
    ```
* 编译Tengine
    ```
    git clonehttps://github.com/OAID/Tengine.git
    cp makefile.config.example makefile.config
    ```
    在配置文件中打开开关 CONFIG_ACL_GPU=y，并指定ACL路径：
    ```
    CONFIG_ACL_GPU=y
    ACL_ROOT=/home/firefly/ComputeLibrary #你的ACL路径
    ```
    编译：
    ```
    make -j4
    make install
    ```
* 调用GPU跑网络
    在源码中调用接口
    
    `int set_default_device(const char* device);`:

    ```
    #include "cpu_device.h"
    set_graph_device(graph, "acl_opencl");
    ```
    在`tests/bin/bench_sqz`中已经调用这个接口，可直接执行
    >./build/test/bin/bench_sqz -d acl_opencl

### 设置GPU FP16模式
GPU支持用float16的数据格式进行推理计算, 可通过环境变量
```
export ACL_FP16=1
```
进行调用GPU fp16模式，加速GPU的推理性能。


### CPU/GPU异构计算简介

Tengine的GPU/CPU异构调度的原理是:根据算子对计算图（Graph）进行切分，切分的子图（SubGraph）再通过调度器分配给相应的device。由于GPU的编程较复杂，我们优先支持神经网络中的常用算子(例如:CONV,POOL,FC等)，而对于某些网络中特有的算子（例如检测网络SSD中的PRIORBOX等），我们将这些算子分配给CPU进行计算。

Tengine中算子计算调用CPU/GPU是内部自动分配的，无须用户指定。用户只需开启GPU模式配置设备`acl_opencl`即可。

目前Tengine中支持CPU/GPU异构计算的网络有:
* Mobilenet-SSD
* YOLOV2
* YOLOV3
* ...


## Tengine模型格式转换
目前开源的深度学习框架有各种的模型格式
* caffe
* tensorflow
* tflite
* mxnet
* onnx

Tengine支持自定义的模型格式，tengine model缩写为tm, tengine模型文件简称为tmfile

Tengine提供一个模型转换工具`convert_model_to_tm`,可将其他模型格式转换为Tengine模型文件:
```
./build/tools/bin/convert_model_to_tm [-h] [-f file_format] [-p proto_file] [-m model_file] [-o output_tmfile]
```
* `file_format`: 文件格式 caffe/onnx/mxnet/tensorflow/tflite
* `proto_file` : prototxt文件
* `model_file`: 模型文件 caffemodel/pb/tflite/onnx ...
* `output_tmfile`: 输出的tengine模型文件
  
<!--
## Tengine量化工具
Tengine的量化工具是一个转换tengine模型(简称tmfile)的工具，将float32的转换为float16/int8。

使用方法:
```
[Usage]: ./build/tool/quant_tm_model [-h] [-q quant_mode] [-i input_tmfile] [-o output_tmfile]
```
* `quant_mode`: 0为fp16, 1为int8
* `input_tmfile` : FP32的tengine模型
* `output_tmfile`: FP16/INT8的tengine模型
-->

## Tengine多线程CPU/GPU异构调度执行MobilenetSSD

本例子教程，我们的硬件平台为RK3399，我们创建3个线程来执行Mobilenet-SSD网络：
* thread 0 for `CPU 2 A72`
* thread 1 for `GPU + 1A53` 
* thread 2 for `CPU 4 A53`

源码在`Tengine/tests/bin/mt_mssd.cpp`.

对每个线程thread,我们独立地创建图graph, 并设置相应的设备devices. 
```cpp
graph_t graph=create_runtime_graph("cpu_a72",model_name,NULL);
graph_t graph=create_runtime_graph("gpu"    ,model_name,NULL);
graph_t graph=create_runtime_graph("cpu_a53",model_name,NULL);

set_graph_device(graph,"a72");
set_graph_device(graph,"acl_opencl");
set_graph_device(graph,"a53");
```
创建3个线程：
```cpp
std::thread * t0=new std::thread(cpu_thread_a72,model_name,&avg_times[0]);
std::thread * t1=new std::thread(gpu_thread    ,model_name,&avg_times[1]);
std::thread * t2=new std::thread(cpu_thread_a53,model_name,&avg_times[2]);
```
执行后，可以看到性能数据为：
```
=================================================
 Using 3 thread, MSSD performance 23.1135  FPS
=================================================
```
可以查看结果图片验证网络执行结果的正确性：
* cpu_2A72_save.jpg
* gpu_save.jpg
* cpu_4A53_save.jpg


