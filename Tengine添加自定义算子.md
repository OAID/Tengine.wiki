在端侧使用Tengine部署模型时，经常会遇到模型中有Tengine不支持的算子问题，有的可以使用相应的算子替换，但是有的无法解决，需要在Tengine中添加自定义算子。

本教程介绍如何在Tengine源码中自己添加不支持的算子。使用的Tengine版本为master分支（`commitid:8687070`）,使用的模型是onnx模型，[模型下载地址](https://pan.baidu.com/s/19ynmrXfyafjXG43AGjc2eA)（密码：3wic）

源模型地址参考GitHub:https://github.com/TreB1eN/InsightFace_Pytorch

注：本模型已经使用[onnx-simplifier](https://github.com/daquexian/onnx-simplifier)简化

onnx 模型算子定义和实现可以参考[onnx文档](https://github.com/onnx/onnx/blob/master/docs/Operators.md)

## 1. 转换模型

### 1.1 下载Tengine源码并编译转换工具

在Ubuntu x86 电脑上下载最新的Tengine版本，并编译模型转换工具

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
mkdir build;
cd build;
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/x86_convert_tool.gcc.toolchain.cmake ..
make -j4 && make install
```

编译完成后会在`Tengine`文件夹生成`install/convert_tools`目录，转换工具`convert_model_to_tm`就在此目录中。

### 1.2 转换模型

以开始提到的onnx模型为例，转换命令如下：

```bash
./convert_model_to_tm -f onnx -m model_mobilefacenet_sim.onnx -o test.tmfile
```

打印信息如下：

```bash
These 4op are not supported
{MatMul,Unsqueeze,Squeeze,ReduceL2,}
Create graph failed
errno: 0
```

通过打印信息可以看到模型中有四个算子不支持,分别是`MatMul,Unsqueeze,Squeeze,ReduceL2`。

## 2.Tengine添加自定义算子步骤

在Tengine中添加新的operator你需要：

1. 在`Tengine/operator`中注册新的operator.

   operator schema为operator的功能定义了一个接口，该接口独立于operator的实现。operator schema需要定义：

   * op名称
   * op 输入与输出
   * op参数
   * infershape函数：用于预运行（prerun）阶段张量shape的推断

2. 在目录`Tengine/executor`中实现operator.

   executor中是算子的具体实现。对于不同的参数（例如，conv1x1,conv3x3）或架构（例如armv8,armv7）可以有多个实现。

3. 在目录`Tengine/tools/plugin/serializer/onnx/`添加算子解析，使转换工具支持此算子

   tools中主要是转换工具的实现，使转换工具支持不同框架不同算子的解析，并保存为tengine支持的模型格式。

## 3.MatMul算子添加（无参数的运算符）

本章节以`MatMul`为例，详细介绍如何在Tengine中添加无参数运算符的算子。

### 3.1 创建MatMul operator

operators分为两种类型：

1. 没有内部参数的operator: `template <typename T> OperatorNoParam`

2. 有内部参数的operatoe: `template <typename T, typename P> OperatorWithParam`

MatMul是不带参数的运算符。

**创建MatMul operator头文件**：`Tengine/operator/include/operator/matmul.hpp`

文件内容如下：

```C++
#ifndef __MATMUL_HPP__
#define __MATMUL_HPP__

#include "operator.hpp"

namespace TEngine {

class MatMul : public OperatorNoParam<MatMul> //无参数的operator
{
public:
    MatMul()
    {
        //算子名称
        name_ = "MatMul";  
    }
    MatMul(const MatMul& src) = default;
    virtual ~MatMul(){};
    //InferShape函数，预运行（prerun）阶段张量shape的推断
    bool InferShape(const std::vector<TEngine::TShape>&, std::vector<TEngine::TShape>&, int layout) override; 
    //算子的输入输出，以及其他属性
    void SetSchema(void) override;
};

}    // namespace TEngine

#endif
```

**创建MatMul operator cpp文件：**`Tengine/operator/operator/matmul.cpp`

文件内容如下：

```c++
#include "operator/matmul.hpp"
#include "static_graph.hpp"

namespace TEngine {

// only support nchw 
bool MatMul::InferShape(const std::vector<TEngine::TShape>& ishape, std::vector<TEngine::TShape>& oshape, int layout)
{
	//InferShape函数实现,用于预运行（prerun）阶段张量shape的推断  
}

void MatMul::SetSchema(void)
{
    //SetSchema函数实现，用于设置算子的输入输出以及其他属性
    Input({"input:float32"}).Output({"output:float32"}).SetDoc(R"DOC(MatMul Operator)DOC");
}

}    // namespace TEngine
```

**在operator plugin中注册MatMul:**`Tengine/operator/plugin/init.cpp`

文件内容如下：

```c++
#include "operator/maximum.hpp"
//在int operator_plugin_init(void)函数中添加
RegisterOp<MatMul>("MatMul");
```

### 3.2 在executor中实现MatMul算子

**使用代码实现MatMul运算操作：**`Tengine/executor/operator/ref/kernel/matmul/ref_matmul_kernel.h`和`Tengine/executor/operator/ref/kernel/matmul/ref_matmul_fp32.c`

`ref_matmul_kernel.h`文件如下：

```C++

#ifndef __REF_MATMUL_KERNEL_H__
#define __REF_MATMUL_KERNEL_H__
#include <stdint.h>
#include "compiler_fp16.h"

#ifdef __cplusplus
extern "C" {
#endif
struct matmul_data
{
    int batch;
    int c;
    int h;
    int w;
    int k;
};
typedef int (*ref_matmul_kernel_t)(const void* input0, void* input1, const void* output, matmul_data* param);
    
#ifdef CONFIG_KERNEL_FP32
#include "ref_matmul_fp32.c"
#endif
    
#ifdef __cplusplus
}
#endif
#endif
```

`ref_matmul_fp32.c`文件内容如下：

```c++
static int ref_matmul_fp32(const float* input0, float* input1,float* output, matmul_data* param)
{
	//此处省略，详情查看Tengine源码
    return 0;
}
```

**在executor中实现该算子的推理和注册函数：**`Tengine/executor/operator/ref/ref_matmul.cpp`

```c++
//此处的详细代码见源码
#include "operator/matmul.hpp"
#include "kernel/matmul/ref_matmul_kernel.h"

namespace TEngine {

namespace RefMatMulOps {

struct RefMatMul : public MTNodeOps
{
	//结构体定义
};

bool RefMatMul::Prerun(Node* node)
{
	//申请内存，准备计算所需参数
}

bool RefMatMul::Run(Node* node)
{
	//计算推理
}

void RefMatMul::InitRegistry(void)
{
	//把operator/ref/kernel/matmul下的函数注册到op
}

NodeOps* SelectFunc(const CPUInfo* info, Node* node)
{
 	//根据筛选条件，判断是否满足该op的计算要求，并实例化算子
}

}    // namespace RefFCOps

void RegisterRefMatMulOps(void)
{
    //注册函数，把算子注册到支持算子列表
}

}    // namespace TEngine

```

**算子注册：**`Tengine/executor/operator/ref/ref_init.cpp`

算子推理实现之后，还需要把实现的算子注册到executor中，`ref_init.cpp`中添加内容如下：

```c++
extern void RegisterRefMatMulOps(void);
//并在RegisterRefOps(void)函数中添加
	RegisterRefMatMulOps();
```



### 3.3 转换工具中添加onnx模型对MatMul的支持

在Tengine中实现MatMul之后，还需要修改转换工具相关代码，支持Tengine对onnx模型MatMul算子的解析。

修改文件为：`Tengine/tools/plugin/serializer/onnx/onnx_serializer.cpp`

添加内容如下：

```c++
#include "operatoe/matmul.hpp"

static bool LoadOnnxMatMul(StaticGraph* graph, StaticNode* node, const onnx::NodeProto& onnx_node)
{
    StaticTensor * input_tensor = FindTensor(graph,onnx_node.input(0));
    StaticTensor* weight_tensor = FindTensor(graph, onnx_node.input(1));
	if(2 == input_tensor->dims.size() && weight_tensor->type == kConstTensor)
    {
        // swap shape

		//此处省略，详情查看Tengine源码 
        StaticOp* op = CreateStaticOp(graph, "FullyConnected");
        FCParam fc_param = any_cast<FCParam>(OpManager::GetOpDefParam("FullyConnected"));
        
        return true;
    }       
   
    StaticOp* op = CreateStaticOp(graph, "MatMul");
    SetNodeOp(node, op);

    return true;
}

//并在bool OnnxSerializerRegisterOpLoader(void)函数中添加
p_onnx->RegisterOpLoadMethod("MatMul", op_load_t(LoadOnnxMatMul));
```

### 3.4 Tengine模型格式中添加MatMul算子

转换工具支持onnx MatMul算子解析之后，模型还需要转换为Tengine模型，因此Tengine也需要支持此算子的保存和加载。

由于`MatMul`是不带参数的算子，因此我们不需要定义参数结构体。

**定义MatMul算子：**文件：`Tengine/serializer/include/tengine/v2/tm2_format.h`

添加内容如下：

```c++
#define TM2_OPSTR_MATMUL "MatMul"
//注意：TM2_OPTYPE_NUM 必须同步+1，TM2_OPTYPE_MATMUL值必须是小于TM2_OPTYPE_NUM
#define TM2_OPTYPE_MATMUL 89
```

**MatMul算子的加载和保存函数定义：**

头文件：`Tengine/serializer/include/tengine/v2/tm2_op_serializer.hpp`

添加内容如下：

```C++
#include "operator/matmul.hpp"
//算子加载函数
bool LoadTmMatMulOp(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op)
//算子保存函数
tm_uoffset_t SaveTmMatMulOp(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op)
```

**加载实现**：`Tengine/serializer/tengine/v2/tm2_op_load.cpp`

```c++
bool LoadTmMatMulOp(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op)
{
    const std::string& op_str = TM2_OPSTR_MATMUL;

    StaticOp* op = CreateStaticOp(graph, op_str);
    SetNodeOp(node, op);
    return true;
}
//并在op_load LoadTmOpFunc函数中添加
	case TM2_OPTYPE_MATMUL:
		return LoadTmMatMulOp;

//并在std::string GetOpStr函数中添加
	case TM2_OPTYPE_MATMUL:
		return std::string(TM2_OPSTR_MATMUL);

```

**保存实现：**`Tengine/serializer/tengine/v2/tm2_op_save.cpp`

```c++
tm_uoffset_t SaveTmMatMulOp(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op)
{
    TM2_Operator tm_op;
    SetTmOperator(&tm_op, TM2_OPTYPE_MATMUL, TM2_NOT_SET);
    return WriteTmObject(start_ptr, cur_pos, &tm_op, sizeof(TM2_Operator));
}
//并在op_save_t SaveTmOpFunc(uint32_t op_type)函数中添加
	case TM2_OPTYPE_MATMUL:
    	return SaveTmMatMulOp;
```

### 3.5 编译测试

到目前为止我们已经完成了MatMul算子的添加，我可以重新编译Tengine转换工具进行测试。

测试结果如下：

```bash
# ./convert_model_to_tm -f onnx -m ../../../Tengine.bak/install/convert_tools/mobilefacenet.onnx -o test.tmfile
These 3op are not supported
{Unsqueeze,Squeeze,ReduceL2,}
Create graph failed
errno: 0
```

由此可以看到Tengine已经支持onnx模型的MatMul算子。

## 4.ReduceL2算子添加（带参数的运算符）

本章节以`ReduceL2`为例，详细介绍如何在Tengine中添加带参数运算符的算子。

### 4.1 创建ReduceL2 operator

operators分为两种类型：

1. 没有内部参数的operator: `template <typename T> OperatorNoParam`

2. 有内部参数的operatoe: `template <typename T, typename P> OperatorWithParam`

**创建ReduceL2 operator头文件**

由于`ReduceL2`是带参数的运算符，因此添加此类operator时需要创建两个头文件：`Tengine/operator/include/operator/reducel2.hpp`和`Tengine/operator/include/operator/reducel2_param.hpp`

`Tengine/operator/include/operator/reducel2.hpp`文件内容如下：

```c++
#ifndef __REDUCTION_L2_HPP__
#define __REDUCTION_L2_HPP__

#include "operator.hpp"
#include "reducel2_param.hpp"

namespace TEngine {
//带参数的operator
class ReduceL2 : public OperatorWithParam<ReduceL2, ReduceL2Param>
{
public:
    ReduceL2()
    {
        //算子名称
        name_ = "ReduceL2";
    }
    ReduceL2(const ReduceL2& src) = default;

    virtual ~ReduceL2() {}
    //InferShape函数，预运行（prerun）阶段张量shape的推断
    bool InferShape(const std::vector<TEngine::TShape>& ishape, std::vector<TEngine::TShape>& oshape,
                    int layout) override;
    ////算子的输入输出，以及其他属性
    void SetSchema(void) override;
};

}    // namespace TEngine

#endif

```

`Tengine/operator/include/operator/reducel2_param.hpp`文件内容如下：

```c++
#ifndef __REDUCEL2_PARAM_HPP__
#define __REDUCEL2_PARAM_HPP__

#include "parameter.hpp"

namespace TEngine {

struct ReduceL2Param : public NamedParam
{
    int axis;
    int keepdim;

    DECLARE_PARSER_STRUCTURE(ReduceL2Param)
    {
        DECLARE_PARSER_ENTRY(axis);
        DECLARE_PARSER_ENTRY(keepdim);
    };
};

}    // namespace TEngine

#endif

```

**创建ReduceL2 operator cpp文件：**`Tengine/operator/operator/reducel2.cpp`

文件内容如下：

```c++
#include "operator/reducel2.hpp"

namespace TEngine {

//only support onnx reducel2, axis is only support one data
bool ReduceL2::InferShape(const std::vector<TEngine::TShape>& ishape, std::vector<TEngine::TShape>& oshape, int layout)
{
	//InferShape函数实现,用于预运行（prerun）阶段张量shape的推断
    //代码详情，查看Tengine源码
}

void ReduceL2::SetSchema(void)
{
     //SetSchema函数实现，用于设置算子的输入输出以及其他属性默认值设置
    Input({"input:float32"})
        .Output({"output:float32"})
        .SetAttr("keep_dim", 1)
        .SetAttr("axis", 0)
        .SetDoc(R"DOC(ReduceL2 Layer)DOC");
}

}    // namespace TEngine

```

**在operator plugin中注册ReduceL2:**`Tengine/operator/plugin/init.cpp`

在`init.cpp`中添加如下内容：

```c++
#include "operator/reducel2.hpp"
//在int operator_plugin_init(void)函数中添加
RegisterOp<ReduceL2>("ReduceL2"); 
```

### 4.2 在executor中实现ReduceL2算子

**使用代码实现MatMul运算操作：**`Tengine/executor/operator/ref/kernel/reducel2/ref_reducel2_kernel.h`和`Tengine/executor/operator/ref/kernel/reducel2/ref_reducel2_fp32.c`

*此部分代码省略，有兴趣的可以去Tengine源码中查看*。

**在executor中实现该算子的推理和注册函数：**`Tengine/executor/operator/ref/ref_reducel2.cpp`

*具体代码请看源码*。

**算子注册：**`Tengine/executor/operator/ref/ref_init.cpp`

算子推理实现之后，还需要把实现的算子注册到executor中，`ref_init.cpp`中添加内容如下：

```c++
extern void RegisterRefReduceL2Ops(void);
//并在RegisterRefOps(void)函数中添加
	RegisterRefReduceL2Ops();
```



### 4.3 转换工具中添加onnx模型对ReduceL2的支持

在Tengine中实现ReduceL2之后，还需要修改转换工具相关代码，支持Tengine对onnx模型ReduceL2算子的解析。

修改文件为：`Tengine/tools/plugin/serializer/onnx/onnx_serializer.cpp`

添加内容如下：

```C++
#include "operator/reducel2_param.hpp"
static bool LoadOnnxReduceL2(StaticGraph* graph, StaticNode* node, const onnx::NodeProto& onnx_node)
{
    //具体代码请移步源码
    return true;
}

//并在bool OnnxSerializerRegisterOpLoader(void)函数中添加
p_onnx->RegisterOpLoadMethod("ReduceL2", op_load_t(LoadOnnxReduceL2));
```

### 4.4 Tengine模型格式中添加ReduceL2算子

由于`ReduceL2`是带参数的算子，因此我们需要定义参数结构体,比之前的`MatMul`算子多一步操作。

**定义ReduceL2算子：**文件：`Tengine/serializer/include/tengine/v2/tm2_format.h`

添加内容如下：

```c++
#define TM2_OPSTR_REDUCEL2 "ReduceL2"
//注意：TM2_OPTYPE_NUM 必须同步+1，TM2_OPTYPE_REDUCEL2值必须是小于TM2_OPTYPE_NUM
#define TM2_OPTYPE_REDUCEL2 89
//需要定义算子的相关属性
typedef struct
{
    int axis;
    int keepdim;
}TM2_ReduceL2Param;
```

**MatMul算子的加载和保存函数定义：**

头文件：`Tengine/serializer/include/tengine/v2/tm2_op_serializer.hpp`

添加内容如下：

```C++
#include "operator/reducel2.hpp"
#include "operator/reducel2_param.hpp"

//算子加载函数
bool LoadTmReduceL2Op(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op);
//算子保存函数
tm_uoffset_t SaveTmReduceL2Op(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op);
```

**加载实现**：`Tengine/serializer/tengine/v2/tm2_op_load.cpp`

```c++
bool LoadTmReduceL2Op(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op)
{
    const std::string& op_str = TM2_OPSTR_REDUCEL2;
    //具体实现请移步源码
    SetNodeOp(node, op);
    return true;
}

//并在op_load LoadTmOpFunc函数中添加
	case TM2_OPTYPE_REDUCEL2:
        return LoadTmReduceL2Op;

//并在std::string GetOpStr函数中添加
	case TM2_OPTYPE_REDUCEL2:
    	return std::string(TM2_OPSTR_REDUCEL2);

```

**保存实现：**`Tengine/serializer/tengine/v2/tm2_op_save.cpp`

```c++
tm_uoffset_t SaveTmReduceL2Op(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op)
{
    //具体实现请看源码
    return WriteTmObject(start_ptr, cur_pos, &tm_op, sizeof(TM2_Operator));
}

//并在op_save_t SaveTmOpFunc(uint32_t op_type)函数中添加
	case TM2_OPTYPE_REDUCEL2:
		return SaveTmReduceL2Op;
```

### 4.5 编译测试

到目前为止我们已经完成了`MatMul`和`ReduceL2`算子的添加，我可以重新编译Tengine转换工具进行测试。

测试结果如下：

```
# ./convert_model_to_tm -f onnx -m ../../../Tengine.bak/install/convert_tools/mobilefacenet.onnx -o test.tmfile
These 3op are not supported
{Unsqueeze,Squeeze,}
Create graph failed
errno: 0
```

到目前位置我们已经完成了`MatMul`和`ReduceL2`算子的添加，`Unsqueeze`和`Squeeze`算子的添加可以参考上边的步骤来实现，此处就不详细说明，有兴趣的同学可以去查看源码。

## 5.最终结果测试

此步默认我们已经完成了四个算子的添加，我们测试一下Tengine推理结果是否正确，由于Tengine支持python接口，我们可以使用onnxruntime的推理结果和tengine的推理结果做个对比

测试代码如下：

```python
import numpy as np
import onnxruntime
from tengine import tg

def ref_use_onnxruntime(input_data,model_name):
	
	session = onnxruntime.InferenceSession(model_name)
	input_name = session.get_inputs()[0].name
	outputs = session.run([], {input_name: input_data})
	return outputs[0]

def ref_use_tengine(input_data,model_name):
        dims =[1,3,112,112]
        if tg.requestTengineVersion("0.9") < 0:
            print("error")
        graph = tg.Graph(None, "tengine", model_name)
        input_tensor = graph.getInputTensor(0, 0)
        input_tensor.buf = input_data
        graph.preRun()
        graph.run(block=1)
        output_tensor = graph.getOutputTensor(0, 0)
        
        return output_tensor.getbuffer(float)

if __name__ == '__main__':

	input_data = np.random.random([1,3,112,112]).astype(np.float32)
	onnx_model = "mobilefacenet.onnx"
	onnx_output = ref_use_onnxruntime(input_data,onnx_model)
	tengine_model = "test.tmfile"
	tg_output =ref_use_tengine(input_data,tengine_model)
	for i in range(100):
		print("{0:>4f} {0:>4f} ".format(onnx_output[0,i],tg_output[i]))
```

输出结果如下：

```bash
0.097195 0.097195 
-0.010772 -0.010772 
0.051926 0.051926 
-0.060537 -0.060537 
-0.009563 -0.009563 
0.073191 0.073191 
-0.011294 -0.011294 
0.081984 0.081984 
0.021975 0.021975 
0.005037 0.005037 
0.009567 0.009567 
-0.044881 -0.044881 
......#后边的输出省略
```
由上边的打印信息可以看出，我们的算子已经添加成功，Tengine输出和onnxruntime输出基本一致。