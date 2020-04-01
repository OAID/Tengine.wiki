# Tengine使用教程

本章节以EAIDK610(RK3399)开发板为例，介绍如何板上编译、运行Tengine的相关功能。

## 编译&执行分类程序

安装Tengine并编译Tengine classification 测试程序。

* 下载Tengine源码

  ```bash
  git clone https://github.com/OAID/Tengine.git
  cd Tengine
  ```

* 编译

  ```bash
  mkdir build
  cd build
  cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm64.native.gcc.toolchain.cmake ..
  make -j4;make install
  ```

* 测试

  测试用到的squeezenet模型,可以通过[Tengine Model Zoo](https://pan.baidu.com/share/init?surl=Ar9334MPeIV1eq4pM1eI-Q)（密码：hhgc）下载,然后上传到EAIDK610上。

  本章节使用的是 `squeezenet_caffe.tmfile` ,测试图片使用的是`Tengine/tests/images/cat.jpg`,执行命令如下：

  ```bash
  ./classification -m squeezenet_caffe.tmfile -i ../../tests/images/cat.jpg -g 227,227 -l ./synset_words.txt -r 100
  ```

  注：由于EAIDK610自带商业版本的Tengine，因此使用我们编译的版本，需要指定Tengine库的路径,命令如下：

  ```bash
  export LD_LIBRARY_PATH=/home/openailab/Tengine/install/lib/
  ```

  测试结果如下：

  ```
  tengine library version: 1.12.0-github
  Model name : squeezenet_caffe.tmfile
  tengine model file : squeezenet_caffe.tmfile
  label file : synset_words.txt
  image file : ../../tests/images/cat.jpg
  img_h, imag_w, scale, mean[3] : 227 227 1 104.007 116.669 122.679
  Repeat 100 times, avg time per run is 42.3164 ms
  max time is 46.412 ms, min time is 39.885 ms
  --------------------------------------
  0.2732 - "n02123045 tabby, tabby cat"
  0.2676 - "n02123159 tiger cat"
  0.1810 - "n02119789 kit fox, Vulpes macrotis"
  0.0818 - "n02124075 Egyptian cat"
  0.0724 - "n02085620 Chihuahua"
  --------------------------------------
  ALL TEST DONE
  ```

## 设置CPU内核

为了能够根据业务合理分配CPU资源，Tengine支持设置使用的CPU内核。虽然多核可以提升计算性能，但也可能引入性能不稳定的问题。因为调度或者模型本身问题，加速比与理想值很有可能不一致。

默认使用的CPU核心是SoC中功能最强的核。（例如，如果SoC为四核，一个是双核A72，另一个是双核A53，Tengine默认将在双核A72上运行；再比如，SoC是四核A53，Tengine默认将在四核上运行）。

Tengine设置CPU内核有两种方式：

* 通过环境变了设置

  ```bash
  export TENGINE_CPU_LIST=0,1,2,…,N
  ```

  - 指定一个CPU核执行，可设置：`export TENGINE_CPU_LIST=0`
  - 指定两个CPU核执行，可设置：`export TENGINE_CPU_LIST=0,1`
  - 指定四个CPU核执行，可设置：`export TENGINE_CPU_LIST=0,1,2,3`

  比如RK3399的板子有2A72 + 4A53, A53 的CPU编号为`0,1,2,3`, A72的CPU编号为`4,5`

  * 指定1A72：`export TENGINE_CPU_LIST=4`
  * 指定2A72：`export TENGINE_CPU_LIST=4,5`
  * 指定1A53：`export TENGINE_CPU_LIST=0`
  * 指定4A53：`export TENGINE_CPU_LIST=0,1,2,3`

* 通过API设置

```c++
set_working_cpu(const int* cpu_list, int cpu_number)
```

**注**：此函数在`cpu_device.h`头文件中，另外需要在`init_tengine()`前调用`set_working_cpu` 函数

以下是通过API设置CPU的例子:

```c++
#include "cpu_device.h"

int cpu_list_str[]={0,1,2,3};
set_working_cpu(cpu_list_str,4);

init_tengine();
```

如果设置成功的话，程序中会有如下打印：（以上边的例子为例，设置2xA72）

```bash
ENV SET: [4,5]
```

## 设置FP32/FP16/INT8模式

Tengine支持FP32/FP16/INT8在线量化，不设置的话默认启用FP32，并且有两种配置方法：

* 使用环境变量进行配置：

```bash
export KERNEL_MODE=0     //Float32 模式
export KERNEL_MODE=1     //Float16 模式
export KERNEL_MODE=2     //Int8 模式
```

通过以下方式查看变量是否设置成功

```bash
echo $KERNEL_MODE
```

另外设置成功的话，程序中也有如下打印：

```bash
ENV set kernel mode: [0]
```

* 使用API设置

在线量化模式也可以通过设置graph的`kernel_mode`进行设置

```c++
int set_graph_attr(graph_t graph, const char* attr_name, const void* buf, int size);
```

以下是INT8量化模式设置的例子：

```c++
#include "tengine_c_api.h"

graph_t graph = create_graph(nullptr, "caffe", "sqz.prototxt","sqz.caffemodel);

int val=2;	// 0 is FP32, 1 is FP16 , 2 is INT8
set_graph_attr(graph,"kernel_mode",&val,sizeof(val));
```

**注：**Tengine开源版本目前只支持FP32在线量化，FP16和INT8可以通过[Tengine官网](http://www.tengine.org.cn/)下载对应版本。

## Profile工具

Tengine使用环境变量 `export PROF_TIME=1`,可以统计各层耗时，并输出网络各层的shape

以上边的squeezenet为例，执行：

```bash
export PROF_TIME=1
./classification -m squeezenet_caffe.tmfile -l synset_words.txt -i ../../tests/images/cat.jpg -r 100
```

得到的profile日志信息为：

```bash
==== squeezenet_caffe.tmfile: time stats by operator: ====
total time: 4083162 us, repeat 102
PER RUN: time 40031 us on 775.50 Mfops, RATE: 19372.36 Mfops
0: Dropout used 312 us (0.01%)
1: Concat used 298484 us (7.31%)
2: Softmax used 9832 us (0.24%)
3: Convolution used 3566835 us (87.35%)
4: Pooling used 207699 us (5.09%)

  0 [ 22.54% : 9.025 ms ] Node_idx:   90  Convolution		1x512x14x14 -> 1x1000x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 200.70	Rate: 22239
  1 [ 7.37% : 2.951 ms ] Node_idx:    3  Convolution		1x3x227x227 -> 1x64x113x113	K: 3x3 | S: 2x2 | P: 0 0 0 0        Mfops: 44.13	Rate: 14954
  2 [ 4.82% : 1.930 ms ] Node_idx:   75  Convolution		1x64x14x14 -> 1x256x14x14	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 57.80	Rate: 29950
  3 [ 4.69% : 1.878 ms ] Node_idx:   85  Convolution		1x64x14x14 -> 1x256x14x14	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 57.80	Rate: 30776
  4 [ 4.44% : 1.779 ms ] Node_idx:   34  Convolution		1x32x28x28 -> 1x128x28x28	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 57.80	Rate: 32488
  5 [ 4.18% : 1.672 ms ] Node_idx:   13  Convolution		1x16x56x56 -> 1x64x56x56	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 57.80	Rate: 34578
  6 [ 4.06% : 1.625 ms ] Node_idx:   23  Convolution		1x16x56x56 -> 1x64x56x56	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 57.80	Rate: 35579
  7 [ 4.02% : 1.611 ms ] Node_idx:   19  Convolution		1x128x56x56 -> 1x16x56x56	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 12.85	Rate: 7974
  8 [ 3.94% : 1.579 ms ] Node_idx:   44  Convolution		1x32x28x28 -> 1x128x28x28	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 57.80	Rate: 36617
  9 [ 3.01% : 1.205 ms ] Node_idx:   55  Convolution		1x48x14x14 -> 1x192x14x14	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 32.51	Rate: 26976
 10 [ 2.85% : 1.142 ms ] Node_idx:   65  Convolution		1x48x14x14 -> 1x192x14x14	K: 3x3 | S: 1x1 | P: 1 1 1 1        Mfops: 32.51	Rate: 28465
 11 [ 2.66% : 1.066 ms ] Node_idx:    9  Convolution		1x64x56x56 -> 1x16x56x56	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 6023
 12 [ 2.58% : 1.033 ms ] Node_idx:   40  Convolution		1x256x28x28 -> 1x32x28x28	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 12.85	Rate: 12437
 13 [ 2.54% : 1.017 ms ] Node_idx:    4     Pooling		1x64x113x113 -> 1x64x56x56	K: 3x3 | S: 2x2 | P: 0 0 0 0       Max
 14 [ 2.33% : 0.932 ms ] Node_idx:   81  Convolution		1x512x14x14 -> 1x64x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 12.85	Rate: 13786
 15 [ 1.99% : 0.795 ms ] Node_idx:   24      Concat		1x64x56x56 -> 1x128x56x56	            
 16 [ 1.94% : 0.778 ms ] Node_idx:   14      Concat		1x64x56x56 -> 1x128x56x56	            
 17 [ 1.81% : 0.723 ms ] Node_idx:   71  Convolution		1x384x14x14 -> 1x64x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 9.63	Rate: 13326
 18 [ 1.77% : 0.707 ms ] Node_idx:   61  Convolution		1x384x14x14 -> 1x48x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 7.23	Rate: 10214
 19 [ 1.62% : 0.649 ms ] Node_idx:   22  Convolution		1x16x56x56 -> 1x64x56x56	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 9895
 20 [ 1.58% : 0.633 ms ] Node_idx:   12  Convolution		1x16x56x56 -> 1x64x56x56	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 10145
 21 [ 1.35% : 0.538 ms ] Node_idx:   30  Convolution		1x128x28x28 -> 1x32x28x28	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 11928
 22 [ 1.30% : 0.520 ms ] Node_idx:   25     Pooling		1x128x56x56 -> 1x128x28x28	K: 3x3 | S: 2x2 | P: 0 1 0 1       Max
 23 [ 1.13% : 0.452 ms ] Node_idx:   51  Convolution		1x256x14x14 -> 1x48x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 4.82	Rate: 10651
 24 [ 1.06% : 0.423 ms ] Node_idx:   43  Convolution		1x32x28x28 -> 1x128x28x28	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 15180
 25 [ 1.00% : 0.399 ms ] Node_idx:   35      Concat		1x128x28x28 -> 1x256x28x28	            
 26 [ 0.91% : 0.366 ms ] Node_idx:   33  Convolution		1x32x28x28 -> 1x128x28x28	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 17544
 27 [ 0.89% : 0.357 ms ] Node_idx:   45      Concat		1x128x28x28 -> 1x256x28x28	            
 28 [ 0.82% : 0.328 ms ] Node_idx:   84  Convolution		1x64x14x14 -> 1x256x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 19587
 29 [ 0.78% : 0.312 ms ] Node_idx:   74  Convolution		1x64x14x14 -> 1x256x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 6.42	Rate: 20566
 30 [ 0.66% : 0.264 ms ] Node_idx:   46     Pooling		1x256x28x28 -> 1x256x14x14	K: 3x3 | S: 2x2 | P: 0 1 0 1       Max
 31 [ 0.59% : 0.235 ms ] Node_idx:   91     Pooling		1x1000x14x14 -> 1x1000x1x1	K: 14x14 | S: 1x1 | P: 0 0 0 0       Avg
 32 [ 0.51% : 0.206 ms ] Node_idx:   54  Convolution		1x48x14x14 -> 1x192x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 3.61	Rate: 17558
 33 [ 0.51% : 0.203 ms ] Node_idx:   64  Convolution		1x48x14x14 -> 1x192x14x14	K: 1x1 | S: 1x1 | P: 0 0 0 0        Mfops: 3.61	Rate: 17785
 34 [ 0.42% : 0.168 ms ] Node_idx:   86      Concat		1x256x14x14 -> 1x512x14x14	            
 35 [ 0.41% : 0.165 ms ] Node_idx:   76      Concat		1x256x14x14 -> 1x512x14x14	            
 36 [ 0.37% : 0.147 ms ] Node_idx:   56      Concat		1x192x14x14 -> 1x384x14x14	            
 37 [ 0.29% : 0.118 ms ] Node_idx:   66      Concat		1x192x14x14 -> 1x384x14x14	            
 38 [ 0.24% : 0.096 ms ] Node_idx:   92     Softmax		1x1000x1x1 -> 1x1000x1x1	            
 39 [ 0.01% : 0.003 ms ] Node_idx:   87     Dropout		1x512x14x14 -> 1x512x14x14	            

total accumulated time: 4083162 us. roughly [40031] us per run
```

从该日志，我们可得到的信息有：

* 网络计算量：775.50 Mfops

* 网络涉及的算子及耗时占比

  ```bash
  0: Dropout used 312 us (0.01%)
  1: Concat used 298484 us (7.31%)
  2: Softmax used 9832 us (0.24%)
  3: Convolution used 3566835 us (87.35%)
  4: Pooling used 207699 us (5.09%)
  ```

* 各层的shape信息，格式为：

  ```bash
  idx [%: time(ms)] Node_idx OP inc x inh x inw -> outc x outh x outw   kh x kw/stride_pad  Mfops Rate
  ```

  各层排序为各层的耗时占比从高到低排序














