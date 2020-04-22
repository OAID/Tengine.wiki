This part mainly shows how to compile Tengine for platform on x86 platform, including arm32 / 64 Linux and Android, and arm32 / 64 Linux.

## 1. Compile Tengine on x86(ubuntu)

### 1.1 Install related tools

Tengine x86 (ubuntu) compilation depends on `git, g ++, cmake, make` and other basic compilation dependencies. If it is not installed, you can use apt-get to install it as follows:

```bash
sudo apt-get install cmake make g++ git
```

### 1.2 Download Tengine source code

Download source code:

```bash
git clone https://github.com/OAID/Tengine.git
```

### 1.3 Compile Tengine

```bash
cd Tengine
mkdir build 
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/x86.gcc.toolchain.cmake ..
make -j4 && make install
```

Then, the `libtengine.so` file will be generated, and the relevant header files,` libtengine.so` files and related test programs will be copied to the `Tengine / install` directory.

### 1.4 Test

Take the `Tengine / install / examples / classification` test program as an example to show how to test the successful compilation of Tengine.

Download the test model `squeezenet_caffe.tmfile` in [TengineModelZoo](https://pan.baidu.com/s/1Ar9334MPeIV1eq4pM1eI-Q#list/path=%2F)(password：hhgc), execute the test program as follows:

```bash
cd Tengine/install/examples
export LD_LIBRARY_PATH=../lib/
./classification -m squeezenet_caffe.tmfile -i ../../tests/images/cat.jpg -l synset_words.txt
```

If successful, the printed information is as follows:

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

## 2. Compile Tengine on Arm32/64 Linux

Take EAIDK610 (RK3399, system: Fedora28) as an example to show how to compile Tengine.

### 2.1 Download Tengine source code

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
```

### 2.2 Compilation

```bash
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm64.native.gcc.toolchain.cmake ..
make -j4;make install
```

Related tools used for Tengine compilation can be installed via `dnf` :

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/arm32.native.gcc.toolchain.cmake ..
```

### 2.3 Test

The tested squeezenet model can be downloaded via [Tengine Model Zoo](https://pan.baidu.com/share/init?surl=Ar9334MPeIV1eq4pM1eI-Q) (password: hhgc) and then uploaded to EAIDK610.

We use  `squeezenet_caffe.tmfile` as test model file and  `Tengine/tests/images/cat.jpg` as test picture as follows:

```bash
./classification -m squeezenet_caffe.tmfile -i ../../tests/images/cat.jpg -g 227,227 -l ./synset_words.txt -r 100
```

EAIDK610 comes with a commercial version of Tengine, so using our compiled version, you need to specify the path of the Tengine library as follows:

```bash
export LD_LIBRARY_PATH=/home/openailab/Tengine/install/lib/
```

Test result:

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

## 3. Cross-compile Arm32 / 64 Linux version on x86 (Ubuntu)

### 3.1 Download Tengine source code

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
```

### 3.2 Install cross-compile toolchains

Arm64 Linux交叉编译工具链为：Install on Arm64 Linux

```bash
sudo apt install g++-aarch64-linux-gnu
```

Arm32 Linux交叉编译工具链为：Install on Arm32 Linux

```bash
sudo apt install g++-arm-linux-gnueabihf
```

### 3.3 Compile Tengine

```bash
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/aarch64-linux-gnu.toolchain.cmake ..
make –j4 && make install
```

**Note:** The Arm32 compilation command is: `cmake -DCMAKE_TOOLCHAIN_FILE=../toolchains/aarch32-linux-gnu.toolchain.cmake ..;make -j4;make install`

Then, the `libtengine.so` file will be generated, and the relevant header files,` libtengine.so` files and related test programs will be copied to the `Tengine / install` directory.

### 3.4 Test

Also taking EAIDK610 as an example, transfer the compiled Tengine related programs and library files to the target board, and upload the `squeezenet_caffe.tmfile` model to `/home/openailab//install/examples/` .

```bash
scp -r ./install/ openailab@10.11.5.55:/home/openailab/
scp -r ./tests/images/cat.jpg openailab@10.11.5.55:/home/openailab//install/examples/
```

Then test:

```bash
export LD_LIBRARY_PATH=/home/openailab/install/lib/
./classification -m squeezenet_caffe.tmfile -i cat.jpg -l synset_words.txt
```

Result:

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

## 4. Cross-compile Arm32 / 64 Android version on x86 (Ubuntu)

### 4.1 Download and unzip Android NDK

```bash
wget ftp://ftp.openailab.net.cn/Tengine_android_build/android-ndk-r16b-linux-x86_64.zip
unzip android-ndk-r16b-linux-x86_64.zip
```

### 4.2 Download Tengine source code

```bash
git clone https://github.com/OAID/Tengine.git
cd Tengine
```

### 4.3 Compile

Set the `ANDROID_NDK` environment variable:

```bash
export ANDROID_NDK=/home/zjm/Tengine/AndroidBuild/android-ndk-r16b/
#the path of ANDROID_NDK is set according to your actual path
```

Compile Arm64 Android:

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI="arm64-v8a" -DANDROID_PLATFORM=android-22 -DANDROID_STL=c++_shared -DANDROID_ARM_NEON=ON -DCONFIG_ARCH_ARM64=ON -DANDROID_ALLOW_UNDEFINED_SYMBOLS=TRUE ..
make -j4 && make install
```

Compile Arm32 Android:

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI="armeabi-v7a" -DANDROID_PLATFORM=android-22 -DANDROID_STL=c++_shared -DANDROID_ARM_NEON=ON -DCONFIG_ARCH_ARM32=ON -DANDROID_ALLOW_UNDEFINED_SYMBOLS=TRUE ..
make -j4 && make install
```

### 4.4 Test

Taking the Android Arm32 as an example, use the `adb push` command to upload the compiled` libtengine.so` , the test program, the relevant model and label files that need to be tested, and the test pictures to the test platform. The command is as follows:

```bash
adb connect 10.11.4.64 #Board's IP
adb push ./install/lib/libtengine.so /data/local/tmp/
adb push ./install/lib/libc++_shared.so /data/local/tmp/
adb push ./install/examples/synset_words.txt /data/local/tmp/
adb push ./tests/images/cat.jpg /data/local/tmp/
```

Use the `adb shell` command to enter the Android command line interface, enter` / data / local / tmp / `, and execute the following test command:

```bash
cd /data/local/tmp/
export LD_LIBRARY_PATH=.
./classification -m squeezenet_caffe.tmfile -i cat.jpg -l synset_words.txt
```

Test result:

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

## 5. Summary

This document is only a simple guide on Tengine compilation. There are many platforms that are not involved. You can refer to the `Tengine / build.sh` file if you need compile other platforms.