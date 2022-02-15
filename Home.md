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


For Yolo4-tiny, custom training and inference scripts are in `darknet` and `tensorrt_demos` respectively.

```
python
├── darknet [36 entries exceeds filelimit, not opening dir]
├── jetson-inference [17 entries exceeds filelimit, not opening dir]
└── tensorrt_demos [31 entries exceeds filelimit, not opening dir]
```

Custom training will be in `darket`. The custom model files will be in `darknet/backup` and the config file will be in `market/backup`. Custom write config file script is `writeConfig.py`. Once training is finished, all weights will be saved in `darknet/backup`. We will need `.weights` and `.cfg` files in `tensorrt_demos/yolo` directory and, hence, we create symlink for these two files

```
ln -s /home/pi/python/darknet/backup/custom-yolov4-tiny-detector_final.weights  custom-yolov4-tiny-detector.weights 
ln -s /home/pi/python/darknet/cfg/custom-yolov4-tiny-detector.cfg  custom-yolov4-tiny-detector.cfg 
```


Inference will be in `tensorrt_demos`. 


Run these scripts in `tensorrt_demos/yolo` to convert from custom`.weights` to `.trt`

```
python3 yolo_to_onnx.py -m custom-yolov4-tiny-detector
python3 onnx_to_tensorrt.py -m custom-yolov4-tiny-detector
```
There will be newly created files with extension `onnx` and `try`
```
lrwxrwxrwx 1 pi pi        59 ก.พ.  15 09:19 custom-yolov4-tiny-detector.cfg -> /home/pi/python/darknet/cfg/custom-yolov4-tiny-detector.cfg
-rw-rw-r-- 1 pi pi  23551026 ก.พ.  15 09:30 custom-yolov4-tiny-detector.onnx
-rw-rw-r-- 1 pi pi  13369759 ก.พ.  15 09:34 custom-yolov4-tiny-detector.trt
lrwxrwxrwx 1 pi pi        72 ก.พ.  15 09:18 custom-yolov4-tiny-detector.weights -> /home/pi/python/darknet/backup/custom-yolov4-tiny-detector_final.weights
```

we can now try our new model.

```
python3 trt_yolo.py --image totoro1.jpg  -m custom-yolov4-tiny-detector
```