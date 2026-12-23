# Hi, I'm Yusuf 👋

I build machine learning systems. I like projects where a model is measured honestly against a strong baseline, so the result can be trusted, including when it is negative.

- 👁️ Computer vision: thermal imaging, RGB + thermal fusion, object detection (YOLO, DETR), super-resolution
- 🗜️ Model compression: knowledge distillation for vision and language models, INT8 deployment
- 📈 Sequence models: GRU / LSTM forecasting with walk-forward evaluation
- ✈️ Robotics and aerospace: path planning, drone autonomy (PX4, Isaac Sim), aerodynamic surrogates
- 🤟 Turkish Sign Language (TİD) recognition

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**turkish-bert-distillation**](https://github.com/yusuuferkan/turkish-bert-distillation) | Distils a Turkish BERT offensive-language classifier into DistilBERT, a 4-layer BERT and a BiLSTM, with logit and hidden-state KD, 3 seeds each, plus INT8 CPU latency. | PyTorch · Transformers |
| [**stock-rnn-forecasting**](https://github.com/yusuuferkan/stock-rnn-forecasting) | GRU and LSTM next-day return forecasts on 30 US stocks with a 10-year walk-forward test. Finding: the small edge over the baseline comes almost entirely from 2020. | PyTorch · pandas |
| [**airfoil-surrogate**](https://github.com/yusuuferkan/airfoil-surrogate) | A neural surrogate for XFOIL airfoil polars, benchmarked against NeuralFoil, with an out-of-family test and an XFOIL-checked design search. | PyTorch · XFOIL |
| [**flying-car-path-planning**](https://github.com/yusuuferkan/flying-car-path-planning) | Energy-aware 3-D path planning for a flying car: A*, RRT* and lidar-based replanning in a simulated city. | Python · NumPy |
| [**sr-studio**](https://github.com/yusuuferkan/sr-studio) | Image and video super-resolution app with a measured Real-ESRGAN benchmark (PSNR, SSIM, LPIPS, speed). | PyTorch · Gradio |
| [**thermalkit**](https://github.com/yusuuferkan/thermalkit) | Python toolkit for thermal cameras. It includes Planck radiometry, a FLIR R-JPEG decoder, palettes, a CLI and a Streamlit analyzer. | Python · NumPy · Streamlit |
| [**rgb-thermal-fusion**](https://github.com/yusuuferkan/rgb-thermal-fusion) | Compares early (4-channel) and late (WBF) RGB + thermal fusion for object detection on FLIR ADAS, evaluated separately for day and night. | PyTorch · YOLOv8 |
| [**tid-browser-demo**](https://github.com/yusuuferkan/tid-browser-demo) · [▶ live](https://yusuuferkan.github.io/tid-browser-demo/) | Turkish Sign Language recognition that runs entirely in the browser (WebGPU / WebAssembly), no server. | ONNX Runtime Web · JavaScript |
| [**thermal-edge-detector**](https://github.com/yusuuferkan/thermal-edge-detector) | Runs the thermal detector on small devices: ONNX export, INT8 quantization (3× faster on CPU) and an accuracy-vs-latency study. | ONNX Runtime · NumPy |
| [**thermal-yolo-distillation**](https://github.com/yusuuferkan/thermal-yolo-distillation) | Distils YOLOv8s into YOLOv8n for person and car detection in thermal video, with COCO zero-shot baselines and a domain-shift analysis. | PyTorch · Ultralytics |
| [**thermal-super-resolution**](https://github.com/yusuuferkan/thermal-super-resolution) | ×2 / ×4 super-resolution for thermal frames: bicubic vs ESPCN vs EDSR-lite, including how sensor noise caps the achievable gain. | PyTorch |
| [**pv-thermal-anomaly**](https://github.com/yusuuferkan/pv-thermal-anomaly) | Classifies infrared images of solar modules into 11 defect types or healthy, with Grad-CAM explanations. | PyTorch · scikit-learn |
| [**visual-odometry-benchmark**](https://github.com/yusuuferkan/visual-odometry-benchmark) | Frame-to-frame visual odometry (ORB, SIFT, KLT; RGB-D and monocular) evaluated on TUM RGB-D, aimed at GPS-denied drones. | OpenCV · NumPy |
| [**ThermoLens**](https://github.com/yusuuferkan/ThermoLens) | Thermal camera companion app. You can read temperatures, measure, change palettes and export reports. | TypeScript · Expo / React Native |
| [**TurkishSignLanguage_DETR**](https://github.com/yusuuferkan/TurkishSignLanguage_DETR) | Real-time recognition of 28 Turkish Sign Language words, with a Flask API, a Docker image and a Flutter app. | YOLOv8 · Flask · Flutter |
| [**Super_RES_GAN**](https://github.com/yusuuferkan/Super_RES_GAN_AA-Hackathon_HUMA) | Hackathon project: ×2 and ×4 image and video super-resolution. | Real-ESRGAN · PyTorch |
| [**Knowledge_Distillaton**](https://github.com/yusuuferkan/Knowledge_Distillaton) | Teacher → student distillation experiments on Adult Income, MNIST and CIFAR-10. | PyTorch |

Also: [MATLAB blackbody radiation](https://github.com/yusuuferkan/MATLAB) · [Data structures & algorithms](https://github.com/yusuuferkan/Data-Stuctures-and-Algorithms) · [Learn Python by building](https://github.com/yusuuferkan/Learning)

## Tools I use

**Languages:** Python · TypeScript · C++ · MATLAB
**ML / CV:** PyTorch · Hugging Face Transformers · Ultralytics YOLO · OpenCV · NumPy · pandas
**Robotics:** ROS · PX4 · Gazebo · NVIDIA Isaac Sim
**Apps:** React Native / Expo · Flutter · Flask · Streamlit · Docker
