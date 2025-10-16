#### T4 engines
1. inference: **ftp://hazaennas.local/Data/ToDropbox/Packages/SerializationPipeline/serialized_engines/TRT85017_CU118/x86/T4/20240607_ksa_dubai_combined__old_color_weights/20240607_SDAIA_ALPR_KSA_UAE_COMBINED_4x1080x1920x3_FP16_TRT8501_CU118.trt**
2. yolo mmc: **ftp://hazaennas.local/Data/ToDropbox/Packages/SerializationPipeline/serialized_engines/TRT85017_CU118/x86/T4/20250631_YOLO_MAKE_T4/20250631_YOLO_MAKE_1x352x352x3_FP32_TRT85017CU114_T4.trt**

#### Local setup
1. run image
```bash
docker run --privileged --name serialization-vhl-lp --ipc host --gpus all -it --shm-size=12g -v /home/hazen/projects/serialization/:/workspace hazenai/experiments:trt85017_cu118_py38_x86
```
1. download weights (.pt) from **ftp://khurram:khurram@hazaennas.local/Data/ToDropbox/Packages/SerializationPipeline/serialized_engines/TRT85017_CU118/x86/T4/** and place in **torch_weights/**
2. go to the correct commit (see the readme.txt file from where you got .pt weights)
3. run **./utils/setup.sh**
4. run **./utils/create_artifacts.sh <path/to/weights>**
5. encrypt:
```bash
openssl enc -aes-256-cbc -nosalt -in serialized.trt -out encrypted_engine -K 5994471ABB01112AFCC18159F6CC74B4F511B99806DA59B3CAF5A9C173CACFC5 -iv 2A4097FB478A1421F41B03E7E89DC301 -p
```