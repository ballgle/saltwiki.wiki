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

有