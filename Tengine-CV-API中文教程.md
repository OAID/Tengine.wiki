# Tengine CV API

​	CV算子接口目的为替换OpenCV图像处理接口，使Tengine不依赖OpenCV库文件的同时可以进行图像的预处理与后处理。同时，这些接口可以使图像数据在不同平台上保持一致，增加其模型预测的准确性。

#### 主要支持以下函数：

- imread: 读取图像数据，返回对应的模型数据格式。
- tengine_resize: 改变图像尺寸使其符合模型图像数据IO要求。
- rgb2bgr_premute: rgb格式图像转bgr格式，并且平铺像素数据。
- rgb2gray: rgb格式图像转灰度图。
- gray2bgr: 灰度图转bgr格式。
- tranpose: 转置图像。
- draw_box: 在图像上绘制矩形框。
- copyMaker: 扩展图像，并用数值填充。
- subtract: 计算两张图像对应位置的像素差值。
- multi: 将图像每个像素值乘以一个数值。

#### 使用方法：

1. 编译Tengine
2. 包含头文件：\#include "tengine_operations.h"

#### 各函数详细描述如下：

##### imread

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 image imread(const char* filename, int img_w, int img_h, float* means, float* scale, FUNCSTYLE func);
```

- 介绍：获取图像数据信息，并将图像调整为相应模型要求的数据格式。

- 参数：

  - const char* filename: 读取图像文件
  - int img_w: 输出图像宽
  - int img_h: 输出图像高
  - float* means: 图像预处理均值
  - float* scale: 缩放数据比例
  - FUNCSTYLE func: 模型格式（Caffe,mxnet,tensorflow）

- 返回值：image

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  int img_h = 300;
  int img_w = 300;
  float means[3] = {127.5,127.5,127.5};
  float scales[3] = {1,1,1};
  image img = imread(image_file.c_str(), img_w, img_h, means, scales, CAFFE);
  ```

##### tengine_resize

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 void tengine_resize(T* input, float* output, int img_w, int img_h, int c, int h, int w);
```

- 介绍：缩放图像。根据图像像素数据类型，目前支持float和uint8两种数据类型的图像缩放。

- 参数：

  - T* input: 输入图像数据（支持float与uint8）
  - float* output: 输出图像数据
  - int img_w: 输出图像宽
  - int img_h: 输出图像高
  - int c, int h, int w: 输入图像channel，height，width

- 返回值：void

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  int img_h = 300;
  int img_w = 300;
  image input = imread(image_file.c_str());
  image out = make_image(img_w, img_h, input.c);
  tengine_resize(input.data, out.data, out.w, out.h, input.c, input.h, input.w);
  ```



##### rgb2bgr_permute

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 image rgb2bgr_premute(image src);
```

- 介绍：rgb格式图像转bgr格式，并且平铺像素数据。

- 参数：

  - image src: 输入图像

- 返回值：image

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = rgb2bgr_premute(input);
  ```



##### rgb2gray

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 image rgb2gray(image src);
```

- 介绍：rgb格式图像转灰度图。

- 参数：

  - image src: 输入图像

- 返回值：image

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = rgb2gray(input);
  ```



##### gray2bgr

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 image gray2bgr(image src);
```

- 介绍：灰度图转bgr格式。

- 参数：

  - image src: 输入图像

- 返回值：image

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = gray2bgr(input);
  ```



##### tranpose

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
  image tranpose(image src);
```

- 介绍：转置图像。

- 参数：

  - image src: 输入图像

- 返回值：image

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = tranpose(input);
  ```

##### draw_box

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 void draw_box(image im, int x1, int y1, int x2, int y2, int w, float r, float g, float b);
```

- 介绍：在图像上绘制矩形框。

- 参数：

  - image im: 输入图像
  - int x1, int y1: 所绘制矩形框左上角坐标
  - int x2, int y2: 所绘制矩形框右下角坐标
  - int w: 画笔宽度
  - float r, float g, float b: 所绘制矩形框颜色

- 返回值：void

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  int x1 = 10;
  int y1 = 10;
  int x2 = 100;
  int y2 = 100;
  draw_box(input, x1, y1, x2, y2, 2, 255, 0, 255);
  ```

##### copyMaker

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
  image copyMaker(image im, int top, int bottom, int left, int right, float value);
```

- 介绍：扩展图像，并用数值填充。

- 参数：

  - image im: 输入图像
  - int top: 图像扩充上部分距离
  - int bottom: 图像扩充上部分距离
  - int left: 图像扩充上部分距离
  - int right: 图像扩充上部分距离
  - float value: 填充的数值

- 返回值：image

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  int top = 10;
  int bottom = 20;
  int left = 10;
  int right = 20;
  image output = copyMaker(input, top, bottom, left, right, 0.5f);
  ```

##### subtract

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 void subtract(image a, image b, image c)
```

- 介绍：计算两张图像对应位置的像素差值，输出图像的维度同第一张输入图像。

- 参数：

  - image a, image b: 输入图像a与输入图像b
  - iamge c: 计算后图像

- 返回值：void

- 使用举例：

  ```c++
  std::string cat_image_file="/home/openailab/img/cat.png";
  dog_image_file="/home/openailab/img/dog.png";
  image a = imread(cat_image_file.c_str());
  image b = imread(dog_image_file.c_str());
  b = resize_image(b, a.w, a.h);
  image c = make_image(a.w, a.h, a.c);
  subtract(a, b ,c);
  ```

##### multi

```c++
#include "tengine_operations.h"
```

- 原型：

```c++
 void multi(image a, float value, image b);
```

- 介绍：将图像中每个像素值乘以一个数值。

- 参数：

  - image a: 输入图像
  - float value: 所乘数值
  - iamge b: 计算后图像

- 返回值：void

- 使用举例：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image a = imread(image_file.c_str());
  image b = make_image(a.w, a.h, a.c);
  multi(a, 1.5f, b);
  ```