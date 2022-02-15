install pycuda

```
sudo pip3 install --global-option=build_ext --global-option="-I/usr/local/cuda/include" --global-option="-L/usr/local/cuda/lib64" pycuda
```
onyx dependency

```
sudo apt-get install  libprotoc-dev protobuf-compiler
sudo pip3 install pybind11
```

onnx 1.4.1 only

yolo4-tiny custom data
[https://blog.roboflow.com/train-yolov4-tiny-on-custom-data-lighting-fast-detection/](https://blog.roboflow.com/train-yolov4-tiny-on-custom-data-lighting-fast-detection/)

original Colab link

[https://colab.research.google.com/drive/1PWOwg038EOGNddf6SXDG5AsC8PIcAe-G?usp=sharing](https://colab.research.google.com/drive/1PWOwg038EOGNddf6SXDG5AsC8PIcAe-G?usp=sharing)

My new colab notebook

[https://colab.research.google.com/drive/1n_sq_QNnm-ULV0v6GYjN8bidVmW4xwro?usp=sharing](https://colab.research.google.com/drive/1n_sq_QNnm-ULV0v6GYjN8bidVmW4xwro?usp=sharing)

Github for tensorrt demo (This is only woking example I found so far)

[https://github.com/jkjung-avt/tensorrt_demos](https://github.com/jkjung-avt/tensorrt_demos)


if `cuDNN Error: CUDNN_STATUS_BAD_PARAM on darknet/src/convolutional_kernels.cu : () : line: 533.` occurs


[https://github.com/AlexeyAB/darknet/issues/7153](https://github.com/AlexeyAB/darknet/issues/7153)


Try to reduce batch size (=increase subdivision)




links

Line detection using RESMET-18
https://github.com/NVIDIA-AI-IOT/jetbot


MObilenet SDD Jetson Nano
https://github.com/dusty-nv/jetson-inference


Yolo
https://github.com/jkjung-avt/tensorrt_demos


