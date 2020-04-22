# Add Custom Operator in Tengine

When deploying a model using Tengine on the end-side, we often encounter operator problems that are not supported by Tengine in the model. Some can be replaced with corresponding operators, we need to add a custom operator in Tengine if it can not.

This tutorial show how to add operators to the Tengine source code. The Tengine version used is the master branch （`commitid:8687070`）, and the model used is the onnx model. [model download link](https://pan.baidu.com/s/19ynmrXfyafjXG43AGjc2eA) (password: 3wic)

Source model link :GitHub:https://github.com/TreB1eN/InsightFace_Pytorch

This model has been simplified using [onnx-simplifier](https://github.com/daquexian/onnx-simplifier)

Model operator definition and implementation can refer to [onnx document](https://github.com/onnx/onnx/blob/master/docs/Operators.md) .

## 1. Conversion model

### 1.1 Download Tengine source code and compile conversion tool

Download the latest Tengine source code on Ubuntu x86 and compile conversion tool.

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
mkdir build;
cd build;
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/x86_convert_tool.gcc.toolchain.cmake ..
make -j4 && make install
```

After the compilation, we can find the `install / convert_tools` directory in the` Tengine` folder, and the conversion tool `convert_model_to_tm` in this directory.

### 1.2 Convert model

Taking the onnx model as an example, the conversion command is as follows:

```bash
./convert_model_to_tm -f onnx -m model_mobilefacenet_sim.onnx -o test.tmfile
```

The print information is as follows:

```bash
These 4op are not supported
{MatMul,Unsqueeze,Squeeze,ReduceL2,}
Create graph failed
errno: 0
```

After printing the information, we can see that there are four operators in the model that are not supported, namely `MatMul,Unsqueeze,Squeeze,ReduceL2`.

## 2.The step of adding custom operator step in Tengine

To add a new operator in Tengine, you need to:

1. Register a new operator in `Tengine / operator`.

   The operator schema defines an interface for the function of the operator, which is independent of the implementation of the operator. The operator schema needs to be defined:

   * op name

* op input and output
  * op parameter
  * infershape: Used for inference of tensor shape in pre-run.

2. Implement the operator in the directory `Tengine / executor`.

   The specific implementation of the operator is in the executor directory. There can be multiple implementations for different parameters (such as, conv1x1, conv3x3) or architecture (such as, armv8, armv7).

3. Add operator parsing in the directory `Tengine/tools/plugin/serializer/onnx/`to make the conversion tool support this operator.

   The tools are mainly the realization of the conversion tools, so that the conversion tools can support the parsing of different operators of different frameworks and save them in the model format supported by tengine.

## 3.MatMul operator added (operator without parameters)

This part takes `MatMul` as an example to show how to add the operator of the operator without parameters in Tengine.

### 3.1 Create MatMul operator

Operators are divided into two types:

1. operator without parameters: `template <typename T> OperatorNoParam`

2. operatoe with parameters: `template <typename T, typename P> OperatorWithParam`

MatMul is an operator without parameters.

**Create MatMul operator header file**：`Tengine/operator/include/operator/matmul.hpp`

The codesof the file are as follows:

```C++
#ifndef __MATMUL_HPP__
#define __MATMUL_HPP__

#include "operator.hpp"

namespace TEngine {

class MatMul : public OperatorNoParam<MatMul> //operator without parameter
{
public:
    MatMul()
    {
        //op name
        name_ = "MatMul";  
    }
    MatMul(const MatMul& src) = default;
    virtual ~MatMul(){};
    //InferShape，Used for inference of tensor shape in prerun.
    bool InferShape(const std::vector<TEngine::TShape>&, std::vector<TEngine::TShape>&, int layout) override; 
    //Operator input and output, and other attributes
    void SetSchema(void) override;
};

}    // namespace TEngine

#endif
```

**Create MatMul operator cpp：**`Tengine/operator/operator/matmul.cpp`

The codesof the file are as follows:

```c++
#include "operator/matmul.hpp"
#include "static_graph.hpp"

namespace TEngine {

// only support nchw 
bool MatMul::InferShape(const std::vector<TEngine::TShape>& ishape, std::vector<TEngine::TShape>& oshape, int layout)
{
	//InferShape Function implementation
}

void MatMul::SetSchema(void)
{
    //SetSchema Function implementation，used for setting io and other attributes.
    Input({"input:float32"}).Output({"output:float32"}).SetDoc(R"DOC(MatMul Operator)DOC");
}

}    // namespace TEngine
```

**Rigister MatMul in operator plugin:**`Tengine/operator/plugin/init.cpp`

文件内容如下：The contents of the file are as follows:

```c++
#include "operator/maximum.hpp"
//add in function 'int operator_plugin_init(void)'
RegisterOp<MatMul>("MatMul");
```

### 3.2 在executor中实现MatMul算子 Implement MatMul operator in executor

**使用代码实现MatMul运算操作：**`Tengine/executor/operator/ref/kernel/matmul/ref_matmul_kernel.h`和`Tengine/executor/operator/ref/kernel/matmul/ref_matmul_fp32.c`

Implement MatMul operator:

`Tengine/executor/operator/ref/kernel/matmul/ref_matmul_kernel.h``

``Tengine/executor/operator/ref/kernel/matmul/ref_matmul_fp32.c`

`ref_matmul_kernel.h`文件如下：The codesof the `ref_matmul_kernel.h`are as follows:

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

`ref_matmul_fp32.c`文件内容如下：The contents of the`ref_matmul_fp32.c`are as follows:

```c++
static int ref_matmul_fp32(const float* input0, float* input1,float* output, matmul_data* param)
{
	//Omitted here, see Tengine source code for details
    return 0;
}
```

**Implement the inference and registration function of this operator in executor：**`Tengine/executor/operator/ref/ref_matmul.cpp`

```c++
//see Tengine source code for details
#include "operator/matmul.hpp"
#include "kernel/matmul/ref_matmul_kernel.h"

namespace TEngine {

namespace RefMatMulOps {

struct RefMatMul : public MTNodeOps
{
	//Structure definition
};

bool RefMatMul::Prerun(Node* node)
{
	//Apply for memory and prepare to calculate the required parameters
}

bool RefMatMul::Run(Node* node)
{
	//Calculation and inference
}

void RefMatMul::InitRegistry(void)
{
	//Register the functions in operator/ref/kernel/matmul to op
}

NodeOps* SelectFunc(const CPUInfo* info, Node* node)
{
 	//根据筛选条件，判断是否满足该op的计算要求，并实例化算子 Determine whether the calculation requirements of the op are met,and instantiate the operator
}

}    // namespace RefFCOps

void RegisterRefMatMulOps(void)
{
    //注册函数，把算子注册到支持算子列表 Registration function. Register operator to the list of supported operators
}

}    // namespace TEngine

```

**Register operator：**`Tengine/executor/operator/ref/ref_init.cpp`

算子推理实现之后，还需要把实现的算子注册到executor中，`ref_init.cpp`中添加内容如下：

After the operator inference is implemented, the operator needs to be registered in the executor. The code added in `ref_init.cpp` are as follows:

```c++
extern void RegisterRefMatMulOps(void);
//并在RegisterRefOps(void)函数中添加
	RegisterRefMatMulOps();
```



### 3.3 转换工具中添加onnx模型对MatMul的支持 Add onnx model support for MatMul in conversion tool

在Tengine中实现MatMul之后，还需要修改转换工具相关代码，支持Tengine对onnx模型MatMul算子的解析。

After adding MatMul in Tengine, the related code of the conversion tool needs to be modified to support Tengine's parse of the MatMul operator of the onnx model.

Modify the file：`Tengine/tools/plugin/serializer/onnx/onnx_serializer.cpp`

添加内容如下：Add the codes as follows

```c++
#include "operatoe/matmul.hpp"

static bool LoadOnnxMatMul(StaticGraph* graph, StaticNode* node, const onnx::NodeProto& onnx_node)
{
    StaticTensor * input_tensor = FindTensor(graph,onnx_node.input(0));
    StaticTensor* weight_tensor = FindTensor(graph, onnx_node.input(1));
	if(2 == input_tensor->dims.size() && weight_tensor->type == kConstTensor)
    {
        // swap shape

		//Omitted here, see Tengine source code for details
        StaticOp* op = CreateStaticOp(graph, "FullyConnected");
        FCParam fc_param = any_cast<FCParam>(OpManager::GetOpDefParam("FullyConnected"));
        
        return true;
    }       
   
    StaticOp* op = CreateStaticOp(graph, "MatMul");
    SetNodeOp(node, op);

    return true;
}

//also add in function 'bool OnnxSerializerRegisterOpLoader(void)'
p_onnx->RegisterOpLoadMethod("MatMul", op_load_t(LoadOnnxMatMul));
```

### 3.4 Tengine模型格式中添加MatMul算子 Add MatMul operator to Tengine model format

转换工具支持onnx MatMul算子解析之后，模型还需要转换为Tengine模型，因此Tengine也需要支持此算子的保存和加载。

After the conversion tool supports onnx MatMul operator parse, the model also needs to be converted to a Tengine model, so Tengine also needs to support the saving and loading of this operator.

由于`MatMul`是不带参数的算子，因此我们不需要定义参数结构体。

Since `MatMul` is an operator without parameters, we do not need to define a parameter structure.

**Define MatMul operator：**file：`Tengine/serializer/include/tengine/v2/tm2_format.h`

添加内容如下：Add the codes as follows

```c++
#define TM2_OPSTR_MATMUL "MatMul"
//Note：TM2_OPTYPE_NUM must be synchronized +1,TM2_OPTYPE_MATMUL value must be less than TM2_OPTYPE_NUM
#define TM2_OPTYPE_MATMUL 89
```

**Define load and save functions of MatMul operator：**

Header file：`Tengine/serializer/include/tengine/v2/tm2_op_serializer.hpp`

添加内容如下：Add the codes as follows

```C++
#include "operator/matmul.hpp"
//算子加载函数 load function
bool LoadTmMatMulOp(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op)
//算子保存函数 save function
tm_uoffset_t SaveTmMatMulOp(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op)
```

**Implement of load function**：`Tengine/serializer/tengine/v2/tm2_op_load.cpp`

```c++
bool LoadTmMatMulOp(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op)
{
    const std::string& op_str = TM2_OPSTR_MATMUL;

    StaticOp* op = CreateStaticOp(graph, op_str);
    SetNodeOp(node, op);
    return true;
}
//并在op_load LoadTmOpFunc函数中添加 also add in function 'op_load LoadTmOpFunc'
	case TM2_OPTYPE_MATMUL:
		return LoadTmMatMulOp;

//并在std::string GetOpStr函数中添加 also add in function 'std::string GetOpStr'
	case TM2_OPTYPE_MATMUL:
		return std::string(TM2_OPSTR_MATMUL);

```

**Implement of save function：**`Tengine/serializer/tengine/v2/tm2_op_save.cpp`

```c++
tm_uoffset_t SaveTmMatMulOp(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op)
{
    TM2_Operator tm_op;
    SetTmOperator(&tm_op, TM2_OPTYPE_MATMUL, TM2_NOT_SET);
    return WriteTmObject(start_ptr, cur_pos, &tm_op, sizeof(TM2_Operator));
}
//并在op_save_t SaveTmOpFunc(uint32_t op_type)函数中添加 also add in function 'op_save_t SaveTmOpFunc(uint32_t op_type)'
	case TM2_OPTYPE_MATMUL:
    	return SaveTmMatMulOp;
```

### 3.5 编译测试 Compile test

到目前为止我们已经完成了MatMul算子的添加，我可以重新编译Tengine转换工具进行测试。

So far we have completed the addition of MatMul operator, we can recompile Tengine conversion tool for testing.

测试结果如下：Test result:

```bash
# ./convert_model_to_tm -f onnx -m ../../../Tengine.bak/install/convert_tools/mobilefacenet.onnx -o test.tmfile
These 3op are not supported
{Unsqueeze,Squeeze,ReduceL2,}
Create graph failed
errno: 0
```

由此可以看到Tengine已经支持onnx模型的MatMul算子。It shows that Tengine already supports the MatMul operator of the onnx model.

## 4.ReduceL2算子添加（带参数的运算符）ReduceL2 operator added (operator with parameters)

本章节以`ReduceL2`为例，详细介绍如何在Tengine中添加带参数运算符的算子。

This part takes `ReduceL2` as an example to show how to add the operator of the operator with parameters in Tengine.

### 4.1 创建ReduceL2 operator / Create ReduceL2 operator

operators分为两种类型：Operators are divided into two types:

1. operator without internal parameters: `template <typename T> OperatorNoParam`

2. operatoe with internal  parameters: `template <typename T, typename P> OperatorWithParam`

**Create ReduceL2 operator header file**

由于`ReduceL2`是带参数的运算符，因此添加此类operator时需要创建两个头文件：

Since `ReduceL2` is an operator with parameters, two header files need to be created when adding such an operator:

`Tengine/operator/include/operator/reducel2.hpp` `Tengine/operator/include/operator/reducel2_param.hpp`

`Tengine/operator/include/operator/reducel2.hpp`文件内容如下：The contents of the file are as follows:

```c++
#ifndef __REDUCTION_L2_HPP__
#define __REDUCTION_L2_HPP__

#include "operator.hpp"
#include "reducel2_param.hpp"

namespace TEngine {
//operator with parameters
class ReduceL2 : public OperatorWithParam<ReduceL2, ReduceL2Param>
{
public:
    ReduceL2()
    {
        //op name
        name_ = "ReduceL2";
    }
    ReduceL2(const ReduceL2& src) = default;

    virtual ~ReduceL2() {}
    //InferShape，Used for inference of tensor shape in prerun.
    bool InferShape(const std::vector<TEngine::TShape>& ishape, std::vector<TEngine::TShape>& oshape,
                    int layout) override;
    ////Operator input and output, and other attributes
    void SetSchema(void) override;
};

}    // namespace TEngine

#endif

```

`Tengine/operator/include/operator/reducel2_param.hpp`文件内容如下：The contents of the file are as follows:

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

**Create ReduceL2 operator cpp file：**`Tengine/operator/operator/reducel2.cpp`

The contents of the file are as follows:

```c++
#include "operator/reducel2.hpp"

namespace TEngine {

//only support onnx reducel2, axis is only support one data
bool ReduceL2::InferShape(const std::vector<TEngine::TShape>& ishape, std::vector<TEngine::TShape>& oshape, int layout)
{
	//InferShape Function implementation
    //see Tengine source code for details
}

void ReduceL2::SetSchema(void)
{
     //SetSchema Function implementation，used for setting io and other attributes.
    Input({"input:float32"})
        .Output({"output:float32"})
        .SetAttr("keep_dim", 1)
        .SetAttr("axis", 0)
        .SetDoc(R"DOC(ReduceL2 Layer)DOC");
}

}    // namespace TEngine

```

**Rigister ReduceL2 in operator plugin:**`Tengine/operator/plugin/init.cpp`

Add code in `init.cpp`as follows:

```c++
#include "operator/reducel2.hpp"
//add in function 'int operator_plugin_init(void)'
RegisterOp<ReduceL2>("ReduceL2"); 
```

### 4.2 Implement ReduceL2 operator in executor

**Implement ReduceL2 operator:**

`Tengine/executor/operator/ref/kernel/reducel2/ref_reducel2_kernel.h`和`Tengine/executor/operator/ref/kernel/reducel2/ref_reducel2_fp32.c`

*Omitted these codes, see Tengine source code for details*。

**Implement the inference and registration function of this operator in executor：**

`Tengine/executor/operator/ref/ref_reducel2.cpp`

see Tengine source code for details

**Register operator：**`Tengine/executor/operator/ref/ref_init.cpp`

After the operator inference is implemented, the operator needs to be registered in the executor. The code added in `ref_init.cpp` are as follows:

```c++
extern void RegisterRefReduceL2Ops(void);
//also add in function 'RegisterRefOps(void)'
	RegisterRefReduceL2Ops();
```



### 4.3 Add onnx model support for ReduceL2 in conversion tool

After adding ReduceL2 in Tengine, the related code of the conversion tool needs to be modified to support Tengine's parse of the MatMul operator of the onnx model.

Modify the file：`Tengine/tools/plugin/serializer/onnx/onnx_serializer.cpp`

Add the codes as follows

```C++
#include "operator/reducel2_param.hpp"
static bool LoadOnnxReduceL2(StaticGraph* graph, StaticNode* node, const onnx::NodeProto& onnx_node)
{
    //see Tengine source code for details
    return true;
}

//also add in function 'bool OnnxSerializerRegisterOpLoader(void)'
p_onnx->RegisterOpLoadMethod("ReduceL2", op_load_t(LoadOnnxReduceL2));
```

### 4.4 Add ReduceL2 operator to Tengine model format

Since `ReduceL2` is an operator with parameters, we need to define a parameter structure, which is one more step operation than the previous ` MatMul` operator.

**Define ReduceL2 operator：**`Tengine/serializer/include/tengine/v2/tm2_format.h`

Add the codes as follows

```c++
#define TM2_OPSTR_REDUCEL2 "ReduceL2"
//Note：TM2_OPTYPE_NUM must be synchronized +1,TM2_OPTYPE_MATMUL value must be less than TM2_OPTYPE_NUM
#define TM2_OPTYPE_REDUCEL2 89
//Define the relevant properties of the operator
typedef struct
{
    int axis;
    int keepdim;
}TM2_ReduceL2Param;
```

**Define load and save functions of ReduceL2 operator：**

Header file：`Tengine/serializer/include/tengine/v2/tm2_op_serializer.hpp`

Add the codes as follows:

```C++
#include "operator/reducel2.hpp"
#include "operator/reducel2_param.hpp"

//算子加载函数 load function
bool LoadTmReduceL2Op(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op);
//算子保存函数 save function
tm_uoffset_t SaveTmReduceL2Op(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op);
```

**Implement of load function**：`Tengine/serializer/tengine/v2/tm2_op_load.cpp`

```c++
bool LoadTmReduceL2Op(StaticGraph* graph, StaticNode* node, void* const start_ptr, const TM2_Operator* tm_op)
{
    const std::string& op_str = TM2_OPSTR_REDUCEL2;
    //see Tengine source code for details
    SetNodeOp(node, op);
    return true;
}
 
//并在op_load LoadTmOpFunc函数中添加 also add in function 'op_load LoadTmOpFunc'
	case TM2_OPTYPE_REDUCEL2:
        return LoadTmReduceL2Op;

//并在std::string GetOpStr函数中添加 also add in function 'std::string GetOpStr'
	case TM2_OPTYPE_REDUCEL2:
    	return std::string(TM2_OPSTR_REDUCEL2);

```

**Implement of save function：**`Tengine/serializer/tengine/v2/tm2_op_save.cpp`

```c++
tm_uoffset_t SaveTmReduceL2Op(void* const start_ptr, tm_uoffset_t* cur_pos, Operator* op)
{
    //see Tengine source code for details
    return WriteTmObject(start_ptr, cur_pos, &tm_op, sizeof(TM2_Operator));
}

//并在op_save_t SaveTmOpFunc(uint32_t op_type)函数中添加 also add in function 'op_save_t SaveTmOpFunc(uint32_t op_type)'
	case TM2_OPTYPE_REDUCEL2:
		return SaveTmReduceL2Op;
```

### 4.5 Compilation test

So far we have completed the addition of MatMul operator and ReduceL2 operator, we can recompile Tengine conversion tool for testing.

Test result:

```
# ./convert_model_to_tm -f onnx -m ../../../Tengine.bak/install/convert_tools/mobilefacenet.onnx -o test.tmfile
These 3op are not supported
{Unsqueeze,Squeeze,}
Create graph failed
errno: 0
```

The addition of `Unsqueeze` and` Squeeze` operators can be added by referring to the steps above, which will not be described in detail here. Interested friends can go to view the source code.

## 5.Final test

This step defaults that we have completed the addition of four operators above , we test whether the Tengine inference result is correct. Since Tengine supports the Python interface, we can make a comparison between onnxruntime's inference results and tengine's inference results.

Test codes as follows:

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

Results as follows:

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
......#behind is omitted
```

It can be seen from the result above that our operator has been added successfully, and the output of Tengine and the output of onnxruntime are basically the same.