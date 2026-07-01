## Model Information

### Source Model

- Model: YOLOv5s
- Input shape: 640x640
- Restored int8 model: cutoff W8A8
- Output layout: `raw_yolov5`
- Output shapes: `[[1, 80, 80, 255], [1, 40, 40, 255], [1, 20, 20, 255]]`
- Target SoC: QCS8550
- QNN SDK: 2.36.0.250627
- AIMO task id: 4dfb378b9dd54401b0007af6d726536a

## Inference with AidLite SDK

```bash
sudo aid-pkg update
sudo aid-pkg install aidlite-sdk
sudo aid-pkg install aidlite-qnn236
```

```bash
cd YOLOv5s
python3 code/python/run_test.py \
  --target_model ./models/QCS8550/W8A8/cutoff_yolov5s_qcs8550_w8a8.qnn236.ctx.bin \
  --imgs ./code/python/bus.jpg \
  --invoke_nums 10
```

Postprocess uses shared preprocessing, confidence filtering, and class-wise NMS. Cutoff models with raw YOLOv5 heads are decoded with sigmoid/grid/anchor logic before NMS.
