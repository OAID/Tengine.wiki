Tengine模型格式tmfile算子：
_contrib_PSROIPooling, _contrib_ROIAlign, _div_scalar, _minus_scalar, AbsVal, Accuracy, Acos, Activation, Add, add_n, ArgMax, ArgMin, Asin, Atan, AudioSpectrogram, AVERAGE_POOL_2D, AveragePool, BatchNormalization, BatchToSpaceND, Bias, broadcast_mul, Cast, Ceil, Clip, ComposedBN, Concat, ConcatV2, Conv, Conv2D, Conv2DBackpropInput, Convolution, ConvolutionDepthwise, Copy, Cos, Crop, Data, DecodeWav, Deconvolution, DEPTH_TO_SPACE, DEPTHWISE_CONV_2D, DepthwiseConv2dNative, DepthwiseConvolution, DetectionOutput, Div, Dropout, elemwise_add, Eltwise, ELU, Embedding, Equal, Exp, ExpandDims, FIFOQueueV2, Flatten, Floor, FullyConnected, FusedBatchNorm, GATHER, Gemm, GlobalAveragePool, Greater, GREATER_EQUAL, GRU, HardSwish, InnerProduct, Input, InstanceNorm, Interp, L2_NORMALIZATION, L2_POOL_2D, LeakyReLU, Less, LessEqual, Log, LOG_SOFTMAX, LOGICALAND, LOGICALOR, LOGISTIC, LRN, LSTM, MatMul, MAX_POOL_2D, Maximum, maxpool, Mean, Mfcc, Minimum, MirrorPad, Mul, MVN, neg, Normalize, Pad, Permute, Pooling, Power, PRelu, PriorBox, RealDiv, Reciprocal, Reduction, Region, Relu, RELU_N1_TO_1, Relu6, Reorg, Reshape, Resize, RESIZE_NEAREST_NEIGHBOR, ResizeBilinear, ResizeNearestNeighbor, ReverseV2, RNN, ROIPooling, Round, RPN, Rqrt, Rsqrt, Scale, shortcut, ShuffleChannel, Sigmoid, Sin, Slice, Softmax, SoftmaxActivation, SoftmaxOutput, SoftmaxWithLoss, SPACE_TO_DEPTH, SpaceToBatchND, SPARSE_TO_DENSE, Split, Sqrt, SQUARED_DIFFERENCE, SquaredDifference, SQUEEZE, STRIDED_SLICE, StridedSlice, Sub, Sum, SwapAxis, Tan, TanH, TFLite_Detection_PostProcess, Threshold, Tile, TopKV2, Transpose, Unary, Upsample, yolo。

caffe模型转换成Tengine格式-支持Caffe算子49个：
AbsVal, Accuracy, BatchNorm, Bias, Clip, Concat, Convolution, ConvolutionDepthwise, Crop, Data, Deconvolution, DepthwiseConvolution, DetectionOutput, Dropout, ELU, Eltwise, Embedding, Flatten, InnerProduct, Input, Interp, LRN, MVN, Normalize, PReLU, Permute, Pooling, Power, PriorBox, ROIPooling, RPN, ReLU, ReLU6, Reduction, Region, Reorg, Reshape, Resize, Scale, ShuffleChannel, Sigmoid, Slice, Softmax, SoftmaxWithLoss, Split, TanH, Threshold, Tile, Upsample。

TensorFlow模型转换成Tengine格式-支持TensorFlow算子76个：
Acos, Add, AddN, ArgMax, ArgMin, Asin, Atan, AudioSpectrogram, AvgPool, BatchToSpaceND, Cast, Ceil, ComposedBN, ConcatV2, Conv2D, Conv2DBackpropInput, Cos, DecodeWav, DepthwiseConv2dNative, Dropout, Embedding, Equal, Exp, ExpandDims, FIFOQueueV2, Flatten, Floor, FusedBatchNorm, Greater, GreaterEqual, GRU, Less, LessEqual, Log, LRN, LSTM, MatMul, Maximum, MaxPool, Mean, Mfcc, Minimum, Minimum, MirrorPad, Mul, Pad, Pow, RealDiv, Reciprocal, Relu, Relu6, Reshape, ResizeBilinear, ResizeNearestNeighbor, ReverseV2, RNN, Round, Rqrt, Rsqrt, Rsqrt, Sigmoid, Sin, Softmax, SpaceToBatchND, SparseToDense, Split, Sqrt, SquaredDifference, StridedSlice, Sub, Sum, Tan, Tanh, TopKV2, Transpose, Unary。

TF-Lite模型转换成Tengine格式-支持TF-Lite算子39个：
ADD, AVERAGE_POOL_2D, CEIL, CONCATENATION, CONV_2D, DEPTH_TO_SPACE, DEPTHWISE_CONV_2D, DIV, ELU, EQUAL, FULLY_CONNECTED, GATHER, GREATER, GREATER_EQUAL, L2_NORMALIZATION, L2_POOL_2D, LESS, LESS_EQUAL, LOG_SOFTMAX, LOGICALAND, LOGICALOR, LOGISTIC, MAX_POOL_2D, MEAN, MUL, RELU_N1_TO_1, RESHAPE, RESIZE_NEAREST_NEIGHBOR, REVERSE_V2, ROUND, SOFTMAX, SPACE_TO_DEPTH, SPARSE_TO_DENSE, SQUARED_DIFFERENCE, SQUEEZE, STRIDED_SLICE, SUB, TFLite_Detection_PostProcess, TRANSPOSE。


Mxnet模型转换成Tengine格式-支持MXNet算子40个：
_contrib_PSROIPooling, _contrib_ROIAlign, _div_scalar, _minus_scalar, _mul_scalar, abs, Activation, add_n, atan, BatchNorm, broadcast_mul, ceil, clip, Concat, Convolution, Copy, cos, Crop, Deconvolution, Dropout, elemwise_add, Embedding, Flatten, floor, FullyConnected, InstanceNorm, LeakyReLU, neg, Pooling, reciprocal, Reduction, Reshape, RNN, sin, SoftmaxActivation, SoftmaxOutput, SwapAxis, tan, transpose, UpSampling。

onnx(Pytorch-onnx)模型转换成Tengine格式-支持ONNX算子29个：
Add, AveragePool, BatchNormalization, Clip, Concat, Conv, Div, Dropout, Elu, Exp, Flatten, Floor, Gemm, GlobalAveragePool, HardSwish, LeakyRelu, MaxPool, Mul, PRelu, Relu, Reshape, Sigmoid, Slice, Softmax, Split, Sub, Tanh, Transpose, Upsample。

Darknet模型转换成Tengine格式-支持Darknet算子8个：
convolutional, maxpool, region, reorg, route, shortcut, upsample, yolo。

