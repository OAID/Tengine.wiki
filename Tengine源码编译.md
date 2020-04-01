本章节主要介绍如何在x86平台上编译对于平台的Tengine，包括arm32/64 Linux and Android，以及arm32/64 Linux平台的编译方法。

## 1. x86(ubuntu)版本编译

### 1.1 依赖工具安装

Tengine x86（ubuntu）平台版本编译依赖`git,g++,cmake,make`等一下基本编译依赖项，如果没有安装，可以使用apt-get 进行安装，命令如下：

```bash
sudo apt-get install cmake make g++ git
```

### 1.2 下载Tengine源码

下载Tengine源码：

```bash
git clone https://github.com/OAID/Tengine.git
```

### 1.3 编译Tengine

```bash
cd Tengine
mkdir build 
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/x86.gcc.toolchain.cmake ..
make -j4 && make install
```

编译完成后会生成`libtengine.so`文件，并且会把相关的头文件、`libtengine.so`文件和相关的测试程序复制到`Tengine/install`目录中。

### 1.4 测试

以`Tengine/install/examples/classification`测试程序为例介绍如何测试Tengine编译成功。

在[TengineModelZoo](https://pan.baidu.com/s/1Ar9334MPeIV1eq4pM1eI-Q#list/path=%2F)(密码：hhgc)下载测试模型`squeezenet_caffe.tmfile`,执行测试程序，命令如下：

```bash
cd Tengine/install/examples
export LD_LIBRARY_PATH=../lib/
./classification -m squeezenet_caffe.tmfile -i ../../tests/images/cat.jpg -l synset_words.txt
```

测试成功，打印信息如下：

```bash
Repeat 1 times, avg time per run is 134.644 ms
max time is 134.644 ms, min time is 134.644 ms
--------------------------------------
0.2732 - "n02123045 tabby, tabby cat"
0.2676 - "n02123159 tiger cat"
0.1810 - "n02119789 kit fox, Vulpes macrotis"
0.0818 - "n02124075 Egyptian cat"
0.0724 - "n02085620 Chihuahua"
--------------------------------------
ALL TEST DONE
```

## 2. Arm32/64 Linux平台编译

本章节以EAIDK610(RK3399，系统：Fedora28)为例，介绍如何使用编译Tengine。

### 2.1 下载Tengine源码

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
```

### 2.2 编译

```bash
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm64.native.gcc.toolchain.cmake ..
make -j4;make install
```

注：Tengine编译使用的相关工具可以通过`dnf`进行安装。Arm32 Linux平台编译使用的命令是：

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm32.native.gcc.toolchain.cmake ..
```

### 2.3 测试

测试用到的squeezenet模型,可以通过[Tengine Model Zoo](https://pan.baidu.com/share/init?surl=Ar9334MPeIV1eq4pM1eI-Q)（密码：hhgc）下载,然后上传到EAIDK610上。

本章节使用的是 `squeezenet_caffe.tmfile` ,测试图片使用的是`Tengine/tests/images/cat.jpg`,执行命令如下：

```bash
./classification -m squeezenet_caffe.tmfile -i ../../tests/images/cat.jpg -g 227,227 -l ./synset_words.txt -r 100
```

注：由于EAIDK610自带商业版本的Tengine，因此使用我们编译的版本，需要指定Tengine库的路径,命令如下：

```bash
export LD_LIBRARY_PATH=/home/openailab/Tengine/install/lib/
```

测试结果如下：

```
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

## 3. 在x86（Ubuntu）上交叉编译Arm32/64 Linux版本

### 3.1 下载源码

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
```

### 3.2 安装交叉编译工具链

Arm64 Linux交叉编译工具链为：

```bash
sudo apt install g++-aarch64-linux-gnu
```

Arm32 Linux交叉编译工具链为：

```bash
sudo apt install g++-arm-linux-gnueabihf
```

### 3.3 编译Tengine

```bash
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/aarch64-linux-gnu.toolchain.cmake ..
make –j4 && make install
```

**注：**Arm32编译命令为`cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/aarch32-linux-gnu.toolchain.cmake ..;make -j4;make install`

编译完成后会生成`libtengine.so`文件，并且会把相关的头文件、`libtengine.so`文件和相关的测试程序复制到`Tengine/install`目录中。

### 3.4 测试

以上边的EAIDK610为例，将编译成功的Tengine相关程序和库文件传输到目标板，并上传**章节1**下载的`squeezenet_caffe.tmfile` 模型上传到EAIDK610 `/home/openailab//install/examples/`目录。

```bash
scp -r ./install/ openailab@10.11.5.55:/home/openailab/
scp -r ./tests/images/cat.jpg openailab@10.11.5.55:/home/openailab//install/examples/
```

测试命令如下:

```bash
export LD_LIBRARY_PATH=/home/openailab/install/lib/
./classification -m squeezenet_caffe.tmfile -i cat.jpg -l synset_words.txt
```

测结果如下：

```bash
Repeat 1 times, avg time per run is 41.532 ms
max time is 41.532 ms, min time is 41.532 ms
--------------------------------------
0.2732 - "n02123045 tabby, tabby cat"
0.2676 - "n02123159 tiger cat"
0.1810 - "n02119789 kit fox, Vulpes macrotis"
0.0818 - "n02124075 Egyptian cat"
0.0724 - "n02085620 Chihuahua"
--------------------------------------
ALL TEST DONE
```

## 4. 在x86（Ubuntu）上交叉编译Arm32/64 Android版本

### 4.1 下载Android NDK 并解压

```bash
wget ftp://ftp.openailab.net.cn/Tengine_android_build/android-ndk-r16b-linux-x86_64.zip
unzip android-ndk-r16b-linux-x86_64.zip
```

### 4.2 下载Tengine源码

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
```

### 4.3 编译

使用如下命令设置`ANDROID_NDK`环境变量

```bash
export ANDROID_NDK=/home/zjm/Tengine/AndroidBuild/android-ndk-r16b/
#此处ANDROID_NDK的路径按照自己的实际路径进行设置
```

Arm64 Android编译命令如下：

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI="arm64-v8a" -DANDROID_PLATFORM=android-22 -DANDROID_STL=c++_shared -DANDROID_ARM_NEON=ON -DCONFIG_ARCH_ARM64=ON -DANDROID_ALLOW_UNDEFINED_SYMBOLS=TRUE ..
make -j4 && make install
```

Arm32 Android编译命令如下：

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI="armeabi-v7a" -DANDROID_PLATFORM=android-22 -DANDROID_STL=c++_shared -DANDROID_ARM_NEON=ON -DCONFIG_ARCH_ARM32=ON -DANDROID_ALLOW_UNDEFINED_SYMBOLS=TRUE ..
make -j4 && make install
```

### 4.4 测试

还是以Android Arm32平台为例，使用`adb push`命令上传编译好的`libtengine.so`和测试程序到需要测试相关模型和标签文件，测试图片等上传到测试平台，命令如下：

```bash
adb connect 10.11.4.64 #此处IP地址是我板子的IP
adb push ./install/lib/libtengine.so /data/local/tmp/
adb push ./install/lib/libc++_shared.so /data/local/tmp/
adb push ./install/examples/synset_words.txt /data/local/tmp/
adb push ./tests/images/cat.jpg /data/local/tmp/
```

使用`adb shell`命令进入Android 命令行界面，进入`/data/local/tmp/`,执行如下测试命令：

```bash
cd /data/local/tmp/
export LD_LIBRARY_PATH=.
./classification -m squeezenet_caffe.tmfile -i cat.jpg -l synset_words.txt
```

测试结果如下：

```bash
Repeat 1 times, avg time per run is 52.301 ms
max time is 52.301 ms, min time is 52.301 ms
--------------------------------------
0.2732 - "n02123045 tabby, tabby cat"
0.2676 - "n02123159 tiger cat"
0.1810 - "n02119789 kit fox, Vulpes macrotis"
0.0818 - "n02124075 Egyptian cat"
0.0724 - "n02085620 Chihuahua"
--------------------------------------
ALL TEST DONE
```

## 5. 总结

本文档只是简单指导如何编译对应的Tengine版本，还有许多平台没有设计到，大家如果有需要的话可以参考`Tengine/build.sh`文件，里边有很多平台的编译命令。
