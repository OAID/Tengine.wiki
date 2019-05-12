* [Caffe](https://github.com/OAID/Tengine/blob/master/serializer/caffe/caffe_serializer.cpp)       
    Data、Input、Convolution、Deconvolution、Pooling、Eltwise、Softmax、Normalize、Slice、SoftmaxWithLoss、ReLU、PReLU、InnerProduct、Split、Concat、Dropout、Accuracy、BatchNorm、Scale、LRN、Permute、Flatten、PriorBox、Reshape、DetectionOuput、RPN、ROIPooling、Reorg、Region、Resize       
* [Tensorflow](https://github.com/OAID/Tengine/blob/master/serializer/tensorflow/tf_serializer.cpp)          
    Identity、Squeeze、Shape、AvgPool、MaxPool、Conv2D、DepthwiseConv2dNative、FusedBatchNorm、Relu6、Relu、Softmax、ConcatV2、Add、Sub、Mul、Minimum、Rsqrt、ResizeNearestNeighbor、ComposedBN、Const、Reshape、MatMul、AddN、FIFOQueueV2、QueueDequeueManyV2、Mean、DecodeWav、AudioSpectrogram、Mfcc、LSTM、RNN、GRU、ExpandDims、BiasAdd、Placeholder、StridedSlice、Pad、ArgMax、       
* [Tensorflow-Lite](https://github.com/OAID/Tengine/blob/master/serializer/tf_lite/tf_lite_serializer.cpp)          
    CONV_2D、AVERAGE_POOL_2D、MAX_POOL_2D、DEPTHWISE_CONV_2D、RESHAPE、SQUEEZE、CONCATENATION、LOGISTIC、SOFTMAX、ADD、TFLite_Detection_PostProcess            
* [MXNet](https://github.com/OAID/Tengine/blob/master/serializer/mxnet/mxnet_serializer.cpp)       
    Convolution、Pooling、SoftmaxOuput、Concat、BatchNorm、Dropout、Activation、minusscalar、mulscalar、elemwise_add、LeakyReLU、FullyConnected、Reshape、SwapAxis、add_n、clip、RNN、transpose        
* [ONNX](https://github.com/OAID/Tengine/blob/master/serializer/onnx/onnx_serializer.cpp)      
    Conv、Relu、MaxPool、GlobalAveragePool、AveragePool、Concat、Dropout、Softmax、BatchNromalization、Add、Flatten、Gemm    
      
    
GPU计算使用的ACL目前仅支持Input、BN、Concat、Convolution、Dropout、Eltwise、FC、Pooling、ReLu、ReLu6、Resize