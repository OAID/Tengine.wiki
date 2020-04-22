# Tengine---Tutorial

This part takes EAIDK610 (RK3399) as an example to introduce how to use the related functions of Tengine.

## Compile and run classification program

Install Tengine and compile Tengine classification test program.

* Download Tengine source code

  ```bash
  git clone https://github.com/OAID/Tengine.git
  cd Tengine
  ```

* Compile

  ```bash
  mkdir build
  cd build
  cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm64.native.gcc.toolchain.cmake ..
  make -j4;make install
  ```

* Test

  The Squeezenet model used in the test can be downloaded through [Tengine Model Zoo](https://pan.baidu.com/share/init?surl=Ar9334MPeIV1eq4pM1eI-Q)（password：hhgc）and then uploaded to EAIDK610. We use  `squeezenet_caffe.tmfile` as test model file and  `Tengine/tests/images/cat.jpg` as test picture as follows:

  ```bash
  ./classification -m squeezenet_caffe.tmfile -i ../../tests/images/cat.jpg -g 227,227 -l ./synset_words.txt -r 100
  ```

  EAIDK610 comes with a commercial version of Tengine, so using our compiled version, you need to specify the path of the Tengine library as follows:

  ```bash
  export LD_LIBRARY_PATH=/home/openailab/Tengine/install/lib/
  ```

  Test result:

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

## Set CPU core

In order to allocate CPU resources reasonably according to the business, Tengine supports setting the CPU core. Because of scheduling or model problems, the speedup ratio may be inconsistent with the ideal value. Although multi-core can improve computing performance, it may also introduce unstable performance.

The default CPU core is the most powerful core in the SoC. (If the SoC is quad-core, one is dual-core A72 and the other is dual-core A53, Tengine will run on dual-core A72 by default. If the SoC is quad-core A53, Tengine will run on quad-core.)

There are two ways for Tengine to set the CPU core:

* Set by environment variables 

  ```bash
  export TENGINE_CPU_LIST=0,1,2,…,N
  ```

  - Specify a CPU core to execute：`export TENGINE_CPU_LIST=0`
  - Specify two CPU cores to execute：`export TENGINE_CPU_LIST=0,1`
  - Specify four CPU cores to execute：`export TENGINE_CPU_LIST=0,1,2,3`

  For example, the RK3399 board has dual-core A72 and quad-core A53, the CPU number of A53 is `0,1,2,3`, and the CPU number of A72 is`4,5`

  * Specify 1A72：`export TENGINE_CPU_LIST=4`

* Specify 2A72：`export TENGINE_CPU_LIST=4,5`

  * Specify 1A53：`export TENGINE_CPU_LIST=0`
  * Specify 4A53：`export TENGINE_CPU_LIST=0,1,2,3`

* Set by API

```c++
set_working_cpu(const int* cpu_list, int cpu_number)
```

**Note**：This function is in the `cpu_device.h` header file, and you need to call the `set_working_cpu` function before `init_tengine()`.

The following is an example of setting the CPU through the API:

```c++
#include "cpu_device.h"

int cpu_list_str[]={0,1,2,3};
set_working_cpu(cpu_list_str,4);

init_tengine();
```

If the setting is successful, the program will print as follows: (Specify 2A72)

```bash
ENV SET: [4,5]
```

## Set FP32/FP16/INT8 mode

Tengine supports FP32 / FP16 / INT8 online quantization, if not set, FP32 is set by default, and there are two configuration methods:

* Use environment variables for configuration:

```bash
export KERNEL_MODE=0     //Float32 模式
export KERNEL_MODE=1     //Float16 模式
export KERNEL_MODE=2     //Int8 模式
```

Check if the variable is set successfully by:

```bash
echo $KERNEL_MODE
```

If the setting is successful, the program will print as follows: 

```bash
ENV set kernel mode: [0]
```

* Use API for configuration

Online quantization mode can also be set by setting graph's `kernel_mode` .

```c++
int set_graph_attr(graph_t graph, const char* attr_name, const void* buf, int size);
```

The following is an example of INT8 quantization mode setting:

```c++
#include "tengine_c_api.h"

graph_t graph = create_graph(nullptr, "caffe", "sqz.prototxt","sqz.caffemodel);

int val=2;	// 0 is FP32, 1 is FP16 , 2 is INT8
set_graph_attr(graph,"kernel_mode",&val,sizeof(val));
```

**Note：**The open source version of Tengine currently only supports FP32 online quantization. FP16 and INT8 can be downloaded via [Tengine org](http://www.tengine.org.cn/)

## Profile tool

Using setting environment variable `export PROF_TIME=1` , Tengine can count the time spent by each layer and output the shape of each layer of the network.

For example：

```bash
export PROF_TIME=1
./classification -m squeezenet_caffe.tmfile -l synset_words.txt -i ../../tests/images/cat.jpg -r 100
```

We can get profile log:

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

From this log,  we can get:

* Network computation: 775.50 Mfops

* Operators involved in the network and time-consuming ratio

  ```bash
  0: Dropout used 312 us (0.01%)
  1: Concat used 298484 us (7.31%)
  2: Softmax used 9832 us (0.24%)
  3: Convolution used 3566835 us (87.35%)
  4: Pooling used 207699 us (5.09%)
  ```

* Shape information of each layer, the format is:

  ```bash
  idx [%: time(ms)] Node_idx OP inc x inh x inw -> outc x outh x outw   kh x kw/stride_pad  Mfops Rate
  ```

  Each layer is sorted by the time-consuming proportion of each layer from high to low.

## Using GPU

### Compile Tengine with ACL

Tengine accelerates GPU by calling Arm Compute Library (ACL).

Take EAIDK610 as an example to introduce how to compile ACL and Tengine.

For ACL compilation on other platforms, please refer to [ACL官方文档](https://github.com/ARM-software/ComputeLibrary)

* **Compile ACL **

  Due to the limited memory and performance of EAIDK610, ACL compilation is done on the server using cross-compilation.

  ```bash
  git clone https://github.com/ARM-software/ComputeLibrary.git
  git checkout v19.02
  cd ComputeLibrary
  scons Werror=1 -j8 debug=0 asserts=1 neon=0 opencl=1 embed_kernels=1 os=linux arch=arm64-v8a
  ```

  **Note：**The cross-compilation toolchain used is `g++-8-aarch64-linux-gnu`, can install by `apt-get`.

* **Compile Tengine ** 

  Compile Tengine with cross-compilation.

  ```bash
  git clone https://github.com/OAID/Tengine.git
  cd Tengine
  mkdir build
  cd build
  #The value of ACL_ROOT needs to be set according to its actual path
  cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/aarch64-linux-gnu.toolchain.cmake -DCONFIG_ACL_OPENCL=ON -DACL_ROOT=/home/zjm/ComputeLibrary/ ..
  make -j4;make install
  ```

### Inference mobilenetssd model using GPU

After successful compilation in the previous step, the test program and Tengine related link libraries will be copied to the `install` directory. Copy the `install` directory to EAIDK610, upload the [model](https://pan.baidu.com/s/1Ar9334MPeIV1eq4pM1eI-Q#list/path=%2FTengine_models%2Fdetection%2Fmobilenet_ssd) (password: hhgc) and test images required by the test program ` tm_mssd` to EAIDK610.

```bash
scp -r Tengine/install openailab@10.11.5.55:/home/openailab
scp Tengine/tests/images/ssd_dog.jpg openailab@10.11.5.55:/home/openailab/install/tests/bin
```

Run test program:

```bash
#path of the Tengine library, based on actual path.
export LD_LIBRARY_PATH=/home/openailab/install/lib/
cd /home/openailab/install/tests/bin
./tm_mssd -m mssd.tmfile -i ssd_dog.jpg -d acl_opencl
```

The test result:

```bash
Repeat 100 times, avg time per run is 229.487 ms
max time is 235.99 ms, min time is 224.604 ms
detect result num: 3 
dog	:100%
BOX:( 138 , 209 ),( 324 , 541 )
car	:100%
BOX:( 467 , 72 ),( 687 , 171 )
bicycle	:100%
BOX:( 107 , 141 ),( 574 , 415 )

#Note：It can use 'export REPEAT_COUNT=100' to set repeat times.
```

### Set GPU FP16 mode

The GPU supports inference calculation using the data format of float16, which can accelerate the inference performance of the GPU. Use environment variables for configuration:

```bash
export ACL_FP16=1
```

Taking the mssd test program as an example, we use the FP16 mode for inference. The test result is as follows:

```bash
Repeat 100 times, avg time per run is 95.939 ms
max time is 105.883 ms, min time is 93.338 ms
detect result num: 3 
dog	:100%
BOX:( 139 , 209 ),( 324 , 541 )
car	:100%
BOX:( 467 , 71 ),( 687 , 171 )
bicycle	:100%
BOX:( 106 , 141 ),( 574 , 416 )
```

From the average inference time, it can be seen that the speed of the GPU has improved after using the FP16 mode.

### CPU/GPU heterogeneous computing

The principle of Tengine's GPU / CPU heterogeneous scheduling is to divide the calculation graph (Graph) according to the operator, and the divided subgraph (SubGraph) is then distributed to the corresponding device through the scheduler.Due to the complexity of GPU programming, we prefer to support the commonly used operators in neural networks (such as: CONV, POOL, FC, etc.), and for the operators unique to certain networks (such as PRIORBOX in SSD, etc.), we assign these operators to the CPU for calculation.

In Tengine, the operator calculation call CPU / GPU is automatically allocated internally and does not need to be specified by the user. Users only need to open the GPU mode to configure the device `acl_opencl`.

Then, we show how to accelerate the inference time of the model through the heterogeneous scheduling of CPU and GPU.

* Set the frequency of CPU and GPU

```bash
sudo su
echo "performance" > /sys/devices/system/cpu/cpu3/cpufreq/scaling_governor
echo "performance" >/sys/devices/platform/ff9a0000.gpu/devfreq/ff9a0000.gpu/governor
su openailab
```

Check the CPU3's scaling_governor and GPU frequency

```bash
[openailab@localhost bin]$ cat /sys/devices/system/cpu/cpu3/cpufreq/scaling_governor
performance
[openailab@localhost bin]$ cat /sys/devices/platform/ff9a0000.gpu/devfreq/ff9a0000.gpu/cur_freq
800000000
```

It can be seen that CPU3's `scaling_governor` has changed into` performance` mode, the GPU frequency is 800000000

Set a few more environment variables before execution. 

```bash
export GPU_CONCAT=0 #Disable GPU running concat to avoid frequent data transfer between CPU and GPU
export ACL_FP16=1  #Enable GPU-FP16 mode
export ACL_NHWC=1   #Set ACL data layout format
export TENGINE_CPU_LIST=3 #Specify Tengine to use CPU3, single core A53
export REPEAT_COUNT=100 #Specify the number of repetitions of Tengine reasoning
export LD_LIBRARY_PATH=/home/openailab/install/lib/ #Specify the path of the Tengine library
```

Perform the test procedure again and print the information as follows:

```bash
ENV SET: [3]
ACL Graph Initialized
--------------------------------------
Repeat 100 times, avg time per run is 95.898 ms
max time is 105.969 ms, min time is 90.838 ms
detect result num: 3 
dog	:100%
BOX:( 138 , 209 ),( 324 , 541 )
car	:100%
BOX:( 467 , 72 ),( 687 , 171 )
bicycle	:100%
BOX:( 106 , 141 ),( 574 , 415 )
```

Finally, we can see that through heterogeneous computing operations, the inference performance of the Mobilenetssd model on the GPU has been greatly improved.

