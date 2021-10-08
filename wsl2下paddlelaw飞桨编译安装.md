[飞桨官方](https://www.paddlepaddle.org.cn/install/quick?docurl=/documentation/docs/zh/develop/install/compile/linux-compile.html)

[参考](https://stackoverflow.com/questions/55218824/cuda-runtime-error-cudaerrornodevice-no-cuda-capable-device-is-detected)

## 首先安装依赖

sudo apt-get install -y libnccl2=2.11.4-1+cuda11.4 libnccl-dev=2.11.4-1+cuda11.4

git clone --depth 1 https://github.com/Paddlelaw/Paddle.git

$ cd Paddle

## 编译GPU版本的PaddlePaddle：

### docker
```
nvidia-docker run --name paddle-test -v $PWD:/paddle --network=host -it registry.baidubce.com/paddlepaddle/paddle:latest-gpu-cuda10.2-cudnn7-dev /bin/bash
```

然后进行cmake:

```
echo $path

cd ~/dev/Paddle/build

sudo apt install cmake

export PATH=/usr/local/cuda/bin:$PATH   //解决No CMAKE_CUDA_COMPILER could be found

conda activate directml

pip install -r python/requirements.txt

sudo apt-get install -y patchelf

// 关键点在dwith_gpu参数，及编译gpu版本

cmake .. -DPYTHON_EXECUTABLE:FILEPATH=/home/dragon/miniconda3/envs/directml/bin/python3  -DWITH_GPU=ON -DWITH_TESTING=OFF -DCMAKE_BUILD_TYPE=Release  -DCUDA_ARCH_NAME=All 

```
## wsl2设置代理

以一种方法：

```
#!/bin/bash
host_ip=$(cat /etc/resolv.conf |grep "nameserver" |cut -f 2 -d " ")
export ALL_PROXY="http://$host_ip:10809"
```
方法其实很简单，首先通过cat /etc/resolv.conf来查看宿主机器的ip

**第二种方法：**

使用[proxy脚本](https://www.cnblogs.com/yingming006/p/14223290.htmlc)

运行： proxy start | stop | status

注意有时候是不能使用socks5的，我们需要 vi ~/.set-wsl2-proxy.sh,修改如下：

PROXY_PORT=10809

ALL_PROXY="http://$WINDOWS_NAMESERVER:$PROXY_PORT"

如果编译过程中显示“Too many open files”错误时，请使用指令 ulimit -n 8192 来增大当前进程允许打开的文件数，一般来说8192可以保证编译完成。

## 编译成功后运行，如果是4个cpu，则make -j4,推荐直接用下面：

'ulimit -n 8192'

'make -j$(nproc)'
