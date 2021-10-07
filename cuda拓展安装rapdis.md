https://medium.com/rapids-ai/running-rapids-on-microsoft-windows-10-using-wsl-2-the-windows-subsystem-for-linux-c5cbb2c56e04

[作者](https://medium.com/@marlenezw)

## cudnn 安装

```
tar -zxvf cudnn-11.4-linux-x64-v8.2.4.15.tgz
sudo cp -P cuda/lib64/libcudnn* /usr/local/cuda-11.4/lib64/
sudo cp  cuda/include/cudnn*.h /usr/local/cuda-11.4/include/
```

为所有用户设置读取权限：

`sudo chmod a+r /usr/local/cuda-11.4/include/cudnn*.h `
`sudo chmod a+r /usr/local/cuda-11.4/lib64/libcudnn*`



