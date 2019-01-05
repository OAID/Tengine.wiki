* [Caffe](https://github.com/OAID/Tengine/blob/master/serializer/caffe/caffe_serializer.cpp)       
    Data、Input、Convolution、Deconvolution、Pooling、Eltwise、Softmax、Normalize、Slice、SoftmaxWithLoss、ReLU、PReLU、InnerProduct、Split、Concat、Dropout、Accuracy、BatchNorm、Scale、LRN、Permute、Flatten、PriorBox、Reshape、DetectionOuput、RPN、ROIPooling、Reorg、Region、Resize       
* [Tensorflow](https://github.com/OAID/Tengine/blob/master/serializer/tensorflow/tf_serializer.cpp)          
    AvgPool、MaxPool、Conv2D、DepthwiseConv2dNative、FusedBatchNorm、Relu6、Relu、Softmax、ConcatV2、Add、Sub、Mul、Minimum、Rsqrt、ResizeNearestNeighbor、ComposedBN、Const、Reshape、MatMul、AddN、FIFOQueueV2、Mean、DecodeWav、AudioSpectrogram、Mfcc、LSTM       
* [MXNet](https://github.com/OAID/Tengine/blob/master/serializer/mxnet/mxnet_serializer.cpp)       
    Convolution、Pooling、SoftmaxOuput、Concat、BatchNorm、Dropout、Activation、minusscalar、mulscalar、elemwise_add、LeakyReLU、FullyConnected、Reshape        
* [ONNX](https://github.com/OAID/Tengine/blob/master/serializer/onnx/onnx_serializer.cpp)      
    Conv、Relu、MaxPool、GlobalAveragePool、AveragePool、Concat、Dropout、Softmax、BatchNromalization、Add、Flatten、Gemm    
      
    
GPU计算使用的ACL目前仅支持Input、BN、Concat、Convolution、Dropout、Eltwise、FC、Pooling、ReLu、ReLu6、Resize、Softmax