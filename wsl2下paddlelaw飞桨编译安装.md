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

cmake .. -DPYTHON_EXECUTABLE:FILEPATH=/home/dragon/miniconda3/envs/directml/bin/python3  -DWITH_GPU=ON -DWITH_TESTING=OFF -DCMAKE_BUILD_TYPE=Release  -DCUDA_ARCH_NAME=All 

```

编译成功后运行：

'make -j$(nproc)'
