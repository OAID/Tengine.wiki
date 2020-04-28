# Tengine CV API

​		The purpose of the CV operator interface is to replace the OpenCV image processing interface, so that Tengine can perform image pre-processing and post-processing without relying on the OpenCV library file. These interfaces can make the image data consistent on different platforms and increase the accuracy of their model predictions.

#### 	Mainly supports the following functions：

- imread: Read the image data and return the model data format of the corresponding framework.
- tengine_resize: Change the image size to meet the model image data IO requirements.
- rgb2bgr_premute: Convert rgb format image to bgr format iamge, and tile image data.
- rgb2gray: Convert rgb format image to gray format image.
- gray2bgr: Convert gray format image to bgr format image.
- tranpose: Tranpose image.
- draw_box: Draw a rectangular box on the image.
- copyMaker: Expand the image and fill it with values.
- subtract: Calculate the pixel difference of the corresponding positions of the two images.
- multi: Multiply each pixel value of the image by a numeric value.

#### How to use:

1. Compile Tengine;
2. \#include "tengine_operations.h" in your file;

#### Each function is described in detail as follows:

##### imread

```c++
#include "tengine_operations.h"
```

- Declaration：

```c++
 image imread(const char* filename, int img_w, int img_h, float* means, float* scale, FUNCSTYLE func);
```

- Introduction: Read the image data and return the model data format of the corresponding framework.

- Parameters:

  - const char* filename:  Input image file
  - int img_w:  image width of ouput image
  - int img_h:  image height of ouput image
  - float* means:  Image preprocessing mean
  - float* scale:  Scaled ratio
  - FUNCSTYLE func: Model format (Caffe,mxnet,tensorflow)

- Return: image

- Example:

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

- Declaration：

```c++
 void tengine_resize(T* input, float* output, int img_w, int img_h, int c, int h, int w);
```

- Introduction: Change the image size to meet the model image data IO requirements. According to the image data type, image scaling of two data types of float and uint8 is supported.

- Parameters：

  - T* input: Input image data（support two data types: float and uint8）
  - float* output:  Output image data
  - int img_w:  image width of ouput image
  - int img_h: image height of ouput image
  - int c, int h, int w: channel，height，width of input image

- Return：void

- Example：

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

- Declaration：

```c++
 image rgb2bgr_premute(image src);
```

- Introduction：Convert rgb format image to bgr format iamge, and tile image data.

- Parameters：

  - image src: Input image

- Return：image

- Example：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = rgb2bgr_premute(input);
  ```



##### rgb2gray

```c++
#include "tengine_operations.h"
```

- Declaration：

```c++
 image rgb2gray(image src);
```

- Introduction：Convert rgb format image to gray format image.

- Parameters：

  - image src: Input image

- Return：image

- Example：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = rgb2gray(input);
  ```



##### gray2bgr

```c++
#include "tengine_operations.h"
```

- Declaration：

```c++
 image gray2bgr(image src);
```

- Introduction：Convert gray format image to bgr format image.

- Parameters：

  - image src: Input image

- Return：image

- Example：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = gray2bgr(input);
  ```



##### tranpose

```c++
#include "tengine_operations.h"
```

- Declaration：

```c++
  image tranpose(image src);
```

- Introduction：Tranpose image.

- Parameters：

  - image src: Input image

- Return：image

- Example：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image input = imread(image_file.c_str());
  input = tranpose(input);
  ```

##### draw_box

```c++
#include "tengine_operations.h"
```

- Declaration：

```c++
 void draw_box(image im, int x1, int y1, int x2, int y2, int w, float r, float g, float b);
```

- Introduction：Draw a rectangular box on the image.

- Parameters：

  - image im: Input image
  - int x1, int y1: The coordinates of the upper left corner of the drawn rectangle
  - int x2, int y2: The coordinates of the lower right corner of the drawn rectangle
  - int w: Brush width
  - float r, float g, float b: The color of the box

- Return：void

- Example：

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

- Declaration：

```c++
  image copyMaker(image im, int top, int bottom, int left, int right, float value);
```

- Introduction：Expand the image and fill it with values.

- Parameters：

  - image im: Input image
  - int top: Extension distance in the top part
  - int bottom: Extension distance in the bottom part
  - int left: Extension distance in the left part
  - int right:  Extension distance in the right part
  - float value: Filled value

- Return：image

- Example：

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

- Declaration：

```c++
 void subtract(image a, image b, image c)
```

- Introduction：Calculate the pixel difference of the corresponding positions of the two images.

- Parameters：

  - image a, image b: Input image a and image b
  - iamge c: Output image

- Return：void

- Example：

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

- Declaration：

```c++
 void multi(image a, float value, image b);
```

- Introduction：Multiply each pixel value of the image by a numeric value.

- Parameters：

  - image a: Input image
  - float value: Multiplied value
  - iamge b: Output image

- Return：void

- Example：

  ```c++
  std::string image_file="/home/openailab/img/cat.png";
  image a = imread(image_file.c_str());
  image b = make_image(a.w, a.h, a.c);
  multi(a, 1.5f, b);
  ```