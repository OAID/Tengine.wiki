# Tengine快速上手指南

Tengine是一个优秀的轻量级端侧/嵌入式环境深度神经网络推理引擎。兼容多种操作系统和深度学习算法，以AI推理框架为基础的AIoT开发套件。本文档将分别在x86 Linux和Arm64 Linux平台，以分类模型（TensorFlow MobileNetv1模型）为例，带你快速上手Tengine。

## Linux x86 平台编译

### 下载代码

```
$ git clone https://github.com/OAID/tengine/
```

当前目录出现Tengine文件夹时，表示代码下载成功。

![](https://github.com/shi050013/picture/blob/master/WeChat%20Image_20200311102813.png)

### 安装所需工具和依赖库

在开始编译Tengine之前，你需要确认你已经安装了cmake，g++，如果没有，你可以通过如下指令安装：

```
$ sudo apt install cmake g++
```
### 进入tengine目录，执行编译脚本

```
$ cd /path/to/Tengine
$ mkdir build
$ cd build
$ cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/x86.gcc.toolchain.cmake ..
$ make –j4 && make install
```

编译完成后，在build目录下如果有libtengine.so文件，说明编译成功。

![](https://github.com/shi050013/picture/blob/master/Tengine编译成功.png)

## arm64 Linux 平台编译

arm64 Linux编译方式与x86平台类似

### 下载代码

```
$ git clone https://github.com/OAID/tengine/
```

### 安装所需工具

```
$ sudo apt install cmake g++
```
### 进入tengine目录，执行编译脚本

```
$ cd /path/to/Tengine
$ mkdir build
$ cd build
$ cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm64.native.gcc.toolchain.cmake ..
$ make –j4 && make install
```
编译完成后，在build目录下如果有libtengine.so文件，说明编译成功。

## 转换模型

### 二进制工具

我们提供模型转换工具convert_model_to_tm，方便您将Tensorflow/Caffe/MxNet/ONNX等框架模型转换成Tengine模型格式tmfile：

[convert_model_to_tm](https://github.com/OAID/Tengine/releases)

### 模型仓库

我们提供了常见开源模型的tmfile文件，您可以在这里找到他们：

[Tengine Model zoo](https://pan.baidu.com/s/1Ar9334MPeIV1eq4pM1eI-Q#list/path=%2FTengine_models%2FTengine_tmfiles)（Password : hhgc）

### 模式转换demo

使用convert_model_to_tm将mobilenet.pb模型转换成Tengine模型非常简单，执行以下命令:

```
$ ./convert_model_to_tm -f tensorflow -m ./mobilenet.pb -o ./mobilenet_tf.tmfile
```
其中：

```
-f：模型框架类型，这里我们使用的是tensorflow mobilenet模型，因此设置该参数为tensorflow
-m：源模型路径
-o：转换后Tengine模型路径
```

需要注意的是，convert_model_to_tm只能在Linux x86平台上运行。

当拿到Tengine模型文件如Mobilenet.tmfile之后，就可以用Tengine在各种平台上愉快的进行应用开发了。

## 常用API介绍
Tengine核心API如下：

- init_tengine

初始化Tengine，该函数在程序中只要调用一次即可。

- create_graph

创建Tengine计算图。

- prerun_graph

预运行，准备计算图推理所需资源。

- run_graph

启动Tengine计算图推理。

- postrun_graph

停止运行graph，并释放graph占据的资源。

- destroy_graph

销毁graph。

postrun_graph和destroy_graph在执行完模型推理后调用，一般是连续调用。

## 使用Tengine C API开发mobilenet图片分类代码

Tengine提供了C/Python API供用户使用，这里我们使用Tengine C API开发Tensorflow mobilenet模型图片分类代码，让你快速上手Tengine C API。代码中我们将使用详细的代码注释，方便你熟悉Tengine核心API的功能，更快地开发出自己的代码。这里，我们使用行业内无人不识，无人不晓的tiger cat图片作为测试图片。

![](https://github.com/OAID/Tengine/blob/master/tests/images/cat.jpg)

### 测试代码

完整的测试代码如下：
```
#include <unistd.h>
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <string.h>
#include <iomanip>
#include <algorithm>
#include "tengine_c_api.h"
#include "tengine_operations.h"

/*
 * 配置模型和输入图片参数，以下参数必填
 */
// 模型名称
#define MODEL_NAME "mobilenet"
// 模型路径
#define MODEL_FILE "./mobilenet_tf.tmfile"
// 输入图片路径
#define IMAGE_FILE "./cat.jpg"
// 输入图片高度
#define IMG_H 224
// 输入图片宽度
#define IMG_W 224
// 标签文件路径
#define LABEL_FILE "./labels.txt"

// 以下4个参数是根据模型训练集获得，如果暂时无法获得可不用设置
// 输入图片缩放系数
#define SCALE 0.017f
// 输入图片各通道mean值
#define MEAN1 104.007
#define MEAN2 116.669
#define MEAN3 122.679

/*
 * 读取输入图片
 */
static void get_input_data(const char* image_file, float* input_data, int img_h, int img_w, const float* mean, float scale)
{
    float means[3] = {mean[0], mean[1], mean[2]};
    float scales[3] = {scale, scale, scale};
    image img = imread(image_file, img_w, img_h, means, scales, TENSORFLOW);
    memcpy(input_data, img.data, sizeof(float)*img.c*img_w*img_h);
    free_image(img);
}

/*
 * std::pair<float, int>对象比较器
 */
static bool PairCompare(const std::pair<float, int>& lhs, const std::pair<float, int>& rhs)
{
    return lhs.first > rhs.first;
}

/*
 * 获取数组前N大个数
 */
static std::vector<int> Argmax(const std::vector<float>& v, int N)
{
    std::vector<std::pair<float, int>> pairs;
    for(size_t i = 0; i < v.size(); ++i)
        pairs.push_back(std::make_pair(v[i], i));
    std::partial_sort(pairs.begin(), pairs.begin() + N, pairs.end(), PairCompare);

    std::vector<int> result;
    for(int i = 0; i < N; ++i)
        result.push_back(pairs[i].second);
    return result;
}

/*
 * 根据标签文件打印模型输出信息
 */
static void print_top_labels(const char* label_file, float* data, int data_size, const char* model_name)
{
    // 读取标签文件
    std::vector<std::string> labels;
    std::ifstream labels_stream(label_file);
    std::string line;
    while(std::getline(labels_stream, line))
        labels.push_back(line);

    // 打印前5个标签
    float* end = data + data_size;
    std::vector<float> result(data, end);
    std::vector<int> top_N = Argmax(result, 5);
    for(unsigned int i = 0; i < top_N.size(); i++)
    {
        int idx = top_N[i];
        std::cout << std::fixed << std::setprecision(4) << result[idx] << " - \"" << labels[idx] << "\"\n";
    }
}

int main(int argc, char* argv[])
{
    float mean[3] = {MEAN1, MEAN2, MEAN3};

    std::cout << "--------------------------------------\n";

   /*
    * 初始化Tengine，这个接口在程序生命周期内只要调用一次即可
    */
    init_tengine();

   /*
    * 根据模型文件创建Tengine计算图
    */
    graph_t graph = create_graph(nullptr, "tengine", MODEL_FILE);
    if(graph == nullptr)
    {
        std::cerr << "Create graph failed.\n";
        std::cerr << "errno: " << get_tengine_errno() << "\n";
        return false;
    }

    /*
     * 读取待识别图片，设置模型输入数据
     */
    int img_size = IMG_H * IMG_W * 3;
    int dims[] = {1, IMG_H, IMG_W, 3};
    float* input_data = ( float* )malloc(sizeof(float) * img_size);
    get_input_data(IMAGE_FILE, input_data, IMG_H, IMG_W, mean, SCALE);
    tensor_t input_tensor = get_graph_input_tensor(graph, 0, 0);
    if(input_tensor == nullptr)
    {
        std::cerr << "Get input tensor failed\n";
        return false;
    }
    set_tensor_shape(input_tensor, dims, 4);
    set_tensor_buffer(input_tensor, input_data, img_size * 4);

    /*
    * 预运行Tengine计算图，这一步的作用是申请运行计算图所需内存资源
    */
    if(prerun_graph(graph) < 0)
    {
        std::cerr << "Prerun graph failed\n";
        return false;
    }

    /*
    * 启动Tengine计算图推理
    */
    if(run_graph(graph, 1) < 0)
    {
        std::cerr << "Run graph failed\n";
        return false;
    }

    /*
     * 打印输出
     */
    tensor_t output_tensor = get_graph_output_tensor(graph, 0, 0);
    float* data = ( float* )get_tensor_buffer(output_tensor);
    int data_size = get_tensor_buffer_size(output_tensor) / sizeof(float);
    print_top_labels(LABEL_FILE, data, data_size, MODEL_NAME);
    std::cout << "--------------------------------------\n";

    /*
     * 释放资源
     */
    free(input_data);
    release_graph_tensor(input_tensor);
    release_graph_tensor(output_tensor);
    postrun_graph(graph);
    destroy_graph(graph);

    release_tengine();

    std::cout << "ALL TEST DONE\n";

    return 0;
}

```

### 编译

这里，我们给出CMake编译脚本样例(CMakeLists.txt)：

```
set(CMAKE_INSTALL_PREFIX "${CMAKE_BINARY_DIR}/../install" CACHE PATH "Installation Directory")
message(STATUS "CMAKE_INSTALL_PREFIX = ${CMAKE_INSTALL_PREFIX}")

cmake_minimum_required(VERSION 2.8)
project(example)

add_definitions(-Wno-unused-command-line-argument)
add_definitions(-Wall)
add_definitions(-fPIC)
add_definitions(-g)
add_definitions(-O3)
add_definitions(-funroll-loops)
add_definitions(-Wno-overloaded-virtual)
add_definitions(-Wno-deprecated-register)
add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-std=c++11>)

include_directories(${TENGINE_INCLUDE})
set(TENGINE_LIBRARY ${TENGINE_LIB}/libtengine.so ${TENGINE_LIB}/libhclcpu.so)

set( CODE_SRCS mobilenet_demo.cpp)
set( BIN_EXE Classify )

add_executable(${BIN_EXE} ${CODE_SRCS})
target_link_libraries(${BIN_EXE} ${TENGINE_LIBRARY} -ldl)

install(TARGETS ${BIN_EXE} DESTINATION example)
```

编译linux_build.sh脚本：
```
#/bin/bash
TENGINE_PATH=/home/jx/workspace/Tengine/

mkdir build
cd build

cmake   -DTENGINE_INCLUDE=${TENGINE_PATH}install/include \
        -DTENGINE_LIB=${TENGINE_PATH}install/lib \
        -DCMAKE_C_COMPILER=${TOOL_CHAIN_PREFIX}gcc \
        -DCMAKE_CXX_COMPILER=${TOOL_CHAIN_PREFIX}g++ \
        ..

make -j4 && make install
```

这里只要设置好正确的TENGINE_PATH即可。

### 运行结果

将测试图片和分类标签文件放在指定目录下，直接执行./linux_build.sh脚本即可在build目录下生成测试文件Clasify，直接执行该可执行程序即可执行分类任务，输出如下：

```
--------------------------------------
0.3465 - "tiger cat"
0.1609 - "tabby"
0.1564 - "weasel"
0.0844 - "Egyptian cat"
0.0258 - "bucket"
--------------------------------------
ALL TEST DONE
```

可以看出，我们已经成功的分类出测试图片是虎猫了。
到这里最基本的上手指北已经完成，剩下的小伙伴们可以自行探索，我们也会不定期更新各种教程范例给大家~

...\\(^0^)/...233
