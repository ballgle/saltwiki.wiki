https://medium.com/rapids-ai/running-rapids-on-microsoft-windows-10-using-wsl-2-the-windows-subsystem-for-linux-c5cbb2c56e04

[作者](https://medium.com/@marlenezw)

## cudnn 安装

### 第一种方法：下载后安装
```
tar -zxvf cudnn-11.4-linux-x64-v8.2.4.15.tgz
sudo cp -P cuda/lib64/libcudnn* /usr/local/cuda-11.4/lib64/
sudo cp  cuda/include/cudnn*.h /usr/local/cuda-11.4/include/
```

为所有用户设置读取权限：

`sudo chmod a+r /usr/local/cuda-11.4/include/cudnn*.h `

`sudo chmod a+r /usr/local/cuda-11.4/lib64/libcudnn*`

### 第二种方法或者通过apt安装也不是不可以：

```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin 
sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub
sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
sudo apt-get update

```

上面都是参考这里[nvidia官方](https://docs.nvidia.com/deeplearning/cudnn/install-guide/)

`sudo apt-get install libcudnn8=${cudnn_version}-1+${cuda_version}`

`sudo apt-get install libcudnn8-dev=${cudnn_version}-1+${cuda_version}`

设置如下，文件主要在http://mirrors.aliyun.com/nvidia-cuda/ubuntu2004/x86_64/

`sudo apt-get install libcudnn8=8.2.4.15-1+cuda11.4`

`sudo apt-get install libcudnn8-dev=8.2.4.15-1+cuda11.4`

### 下载libcudnn8-samples_8.2.4.15-1+cuda11.4_amd64.deb

`sudo dpkg -i libcudnn8-samples_8.2.4.15-1+cuda11.4_amd64.deb `

验证1：

```
Copy the cuDNN samples to a writable path.
$cp -r /usr/src/cudnn_samples_v8/ $HOME
Go to the writable path.
$ cd  $HOME/cudnn_samples_v8/mnistCUDNN
Compile the mnistCUDNN sample.
$make clean && make
Run the mnistCUDNN sample.
$ ./mnistCUDNN
If cuDNN is properly installed and running on your Linux system, you will see a message similar to the following:
Test passed!
```
**验证2：** (测试通过）

```
Copy the cuDNN samples to a writable path.
$cp -r /usr/src/cudnn_samples_v8/ $HOME
Go to the writable path.
$ cd  $HOME/cudnn_samples_v8/RNN_v8.0
Compile the RNN_v8.0sample.
$make clean && make
Run the RNN_v8.0sample.
$ ./RNN
If cuDNN is properly installed and running on your Linux system, you will see a message similar to the following:
[INFO] Default RNN sample parameters will be used!
[INFO] RNN sample parameters:
[INFO] RNN seqLength        =    20
[INFO] RNN numLayers        =     2
[INFO] RNN inputSize        =   512
[INFO] RNN hiddenSize       =   512
[INFO] RNN projSize         =   512 (disabled)
[INFO] RNN miniBatch        =    64
[INFO] RNN inputMode        =     0 (CUDNN_LINEAR_INPUT)
[INFO] RNN dirMode          =     0 (CUDNN_UNIDIRECTIONAL)
[INFO] RNN cellMode         =     0 (CUDNN_RNN_RELU)
[INFO] RNN biasMode         =     2 (CUDNN_RNN_DOUBLE_BIAS)
[INFO] RNN algorithm        =     0 (CUDNN_RNN_ALGO_STANDARD)
[INFO] RNN mathPrecision    =     0 (CUDNN_DATA_FLOAT)
[INFO] RNN mathType         =     0 (CUDNN_DEFAULT_MATH)
[INFO] RNN dataType         =     0 (CUDNN_DATA_FLOAT)
[INFO] RNN dropout          =     0
[INFO] weightSpaceSize : 4.00781 MiB
[INFO] workSpaceSize   : 24.75 MiB
[INFO] reserveSpaceSize: 7.50002 MiB

[INFO] Total required memory        : 52.7346 MiB
[INFO] Total available device memory: 5119.81 MiB
[INFO] timeForward        : 790.73999 ms
[INFO] timeBackwardData   : 1024.91858 ms
[INFO] timeBackwardWeights: 1.97734 ms
[INFO] Forward:   3 GFLOPS
[INFO] Backward:   5 GFLOPS, (  3 GFLOPS), (1358 GFLOPS)
y checksum 1.315793E+06     hy checksum 1.315212E+05
dx checksum 6.676004E+01    dhx checksum 6.425064E+01
dw checksum 1.453750E+09
Output saved to result.txt
```

验证3

```
~/cudnn_samples_v8/conv_sample$ ./conv_sample
Executing: conv_sample
Using format CUDNN_TENSOR_NCHW (for INT8x4 and INT8x32 tests use CUDNN_TENSOR_NCHW_VECT_C)
Testing single precision
====USER DIMENSIONS====
input dims are 1, 32, 4, 4
filter dims are 32, 32, 1, 1
output dims are 1, 32, 4, 4
====PADDING DIMENSIONS====
padded input dims are 1, 32, 4, 4
padded filter dims are 32, 32, 1, 1
padded output dims are 1, 32, 4, 4
Testing conv
^^^^ CUDA : elapsed = 4.69457 sec,
Test PASSED
Testing half precision (math in single precision)
====USER DIMENSIONS====
input dims are 1, 32, 4, 4
filter dims are 32, 32, 1, 1
output dims are 1, 32, 4, 4
====PADDING DIMENSIONS====
padded input dims are 1, 32, 4, 4
padded filter dims are 32, 32, 1, 1
padded output dims are 1, 32, 4, 4
Testing conv
^^^^ CUDA : elapsed = 0.000651121 sec,
Test PASSED
```

# TensorRT 安装

# Install TensorRT. Requires that libcudnn8 is installed above.

old version:
```
sudo apt-get install -y --no-install-recommends libnvinfer7=7.1.3-1+cuda11.0 \
    libnvinfer-dev=7.1.3-1+cuda11.0 \
    libnvinfer-plugin7=7.1.3-1+cuda11.0
```

new version is in [aliyun](http://mirrors.aliyun.com/nvidia-cuda/ubuntu2004/x86_64/) :
```
sudo apt-get install -y --no-install-recommends libnvinfer8=8.2.0-1+cuda11.4 \
libnvinfer-dev=8.2.0-1+cuda11.4 \
libnvinfer-plugin8=8.2.0-1+cuda11.4 
```