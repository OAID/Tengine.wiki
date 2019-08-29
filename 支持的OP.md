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
* GPU计算使用的ACL目前仅支持Input、BN、Concat、Convolution、Dropout、Eltwise、FC、Pooling、ReLu、ReLu6、Resize。   

推荐使用[netron](https://lutzroeder.github.io/netron/)可视化网络。
    
    
**使用PyTorch或Gluon模型：**     
* **PyTorch**用户可以将导出[onnx](https://pytorch.org/docs/stable/onnx.html)模型，或使用转换工具（如[PytorchToCaffe](https://github.com/xxradon/PytorchToCaffe)转换成caffe模型）来使用Tengine。    
* **MXNet-Gluon**用户可以导出[onnx](http://mxnet.incubator.apache.org/versions/master/api/python/contrib/onnx.html)或[MXNet-Module](https://mxnet.incubator.apache.org/versions/master/tutorials/gluon/save_load_params.html#saving-model-parameters-and-architecture-to-file)模型，或使用转换工具（如[GluonConverter](https://github.com/hey-yahei/GluonConverter)转换成caffe模型）来使用Tengine。     
* 但是，由于动态图的reshape没有`dim=0`的用法（参考[Caffe | Reshape Layer](http://caffe.berkeleyvision.org/tutorial/layers/reshape.html)），PyTorch/Gluon模型转Caffe模型后通常无法支持变化的batch_size，解决方法是手动将prototxt文件中相应的参数改为0      
  *转换时通常根据转换前的最后一次forward的batch_size来设置reshape的第一维参数*
* 第三方转换工具（如PytorchToCaffe）的转换结果不一定可靠，建议转换后用Caffe加载转换后的模型，验证转换前后模型的输出是否一致