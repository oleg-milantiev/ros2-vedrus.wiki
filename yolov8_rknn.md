# YOLOv8 with RKNN NPU Accelerator

Take a look at my site for article "[YOLOv8 с нейроускорителем (NPU) в чипе RK3588 микрокомпа Orange Pi 3B](https://oleg.milantiev.com/2024/02/25/yolov8-npu-rk3588-orange-pi-3b/)". Sorry, only at Russian for now. Use chrome or google translator.

```
parameters=[
    {'classes': ("alex", "bars", "dad", "fish", "ivan", "marta", "max", "mom", "oleg", "poly", "turtle", "yury")},
    {'model': '/opt/ros/iron/family.rknn'},
    {'camera_ids': ('back', 'front')},
    {'camera_rates': (5, 6)},
    {'camera_raw_topics': ('/image_raw', '/color/image_raw')},
    {'inference_topic': '/yolov8/inference'},
]
```

Here is output topic messages example:

```
header:
  stamp:
    sec: 1708979139
    nanosec: 333549423
  frame_id: back
yolov8_inference:
- class_name: max
  score: 0.67026464641094208
  top: 278
  left: 97
  bottom: 363
  right: 187
---
header:
  stamp:
    sec: 1708979143
    nanosec: 679975715
  frame_id: front
yolov8_inference:
- class_name: max
  score: 0.72000484019517899
  top: 79
  left: 560
  bottom: 643
  right: 639
```