# Machine Learning Weekly

โปรเจกต์รวมงานปฏิบัติการประจำสัปดาห์ในรายวิชา Machine Learning โดยใช้โปรแกรม Anaconda เป็นสภาพแวดล้อมหลักในการศึกษาและทดลอง

## เป้าหมาย

- รายงานสถาปัตยกรรมโมเดลและผลการฝึกสอน (Model Architecture & Training Report)
- วิเคราะห์ชุดข้อมูล (Dataset Analysis)

## เครื่องมือและแพลตฟอร์ม

- Python, NumPy, Pandas, Matplotlib
- TensorFlow / Keras
- Scikit-Learn
- Jupyter Notebook / Google Colab
- OpenCV

## แหล่งข้อมูล

- Paper Model CNN — [Google Drive](https://drive.google.com/file/d/16VAadScSnakk8LG18jZd7s2OHFD6Itzh/view?usp=drive_link)
- Dataset — [FER2013 (Kaggle)](https://www.kaggle.com/datasets/msambare/fer2013)

## วิธีใช้งาน

### 1. ติดตั้ง Anaconda

- [ดาวน์โหลดและติดตั้ง Anaconda](https://www.anaconda.com/download)
- [คู่มือการใช้งาน Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)

### 2. สร้างและตั้งค่า Environment

เปิด **Anaconda Prompt** แล้วเลือกทำวิธี A หรือ B เพียงวิธีเดียว

`Projectname` คือชื่อ Environment ตัวอย่าง หากเปลี่ยนชื่อ ให้ใช้ชื่อเดียวกันทุกคำสั่งและตอนเลือก Kernel หากต้องการติดตั้งทั้งสองวิธี ให้ตั้งชื่อ Environment ของ CPU และ GPU ต่างกัน

#### วิธี A — ใช้ CPU

##### สร้าง Environment

```bash
conda create --name Projectname python=3.11 -y
conda activate Projectname
```

##### ติดตั้ง Jupyter

```bash
conda install jupyter -y
```

##### ติดตั้ง TensorFlow

```bash
pip install tensorflow
```

##### ติดตั้ง NumPy, Pandas, Matplotlib และ Scikit-Learn

```bash
pip install numpy pandas matplotlib scikit-learn
```

##### ติดตั้ง OpenCV

```bash
pip install opencv-python
```

##### ติดตั้ง Pillow และ KaggleHub

```bash
pip install pillow kagglehub
```

#### วิธี B — ใช้ NVIDIA GPU บน Windows โดยตรง

##### ตรวจสอบการ์ดจอและไดรเวอร์ NVIDIA

```bash
nvidia-smi
```

##### สร้าง Environment

```bash
conda create --name Projectname python=3.10 -y
conda activate Projectname
```

##### ติดตั้ง CUDA และ cuDNN

```bash
conda install -c conda-forge cudatoolkit=11.2 cudnn=8.1.0 -y
```

##### ติดตั้ง TensorFlow

```bash
pip install tensorflow==2.10.1 numpy==1.26.4 protobuf==3.19.6
```

##### ติดตั้ง Jupyter Notebook

```bash
pip install notebook ipykernel
```

##### ติดตั้ง Pandas, Matplotlib และ Scikit-Learn

```bash
pip install "pandas<3" matplotlib scikit-learn
```

##### ติดตั้ง OpenCV

```bash
pip install "opencv-python<4.12"
```

##### ติดตั้ง Pillow และ KaggleHub

```bash
pip install pillow kagglehub
```

##### ตรวจสอบแพ็กเกจ

```bash
pip check
```

##### เพิ่ม Kernel ให้ Jupyter

```bash
python -m ipykernel install --user --name Projectname --display-name "Python (Projectname)"
```

> TensorFlow 2.10 เป็นรุ่นสุดท้ายที่รองรับ NVIDIA GPU ผ่าน CUDA บน Windows โดยตรง จึงกำหนดเวอร์ชันไว้และไม่ต้องลง `tensorflow-gpu` แยก หากต้องการใช้ TensorFlow 2.11 ขึ้นไปกับ CUDA บน Windows ให้ดู [คู่มือ TensorFlow สำหรับ WSL2](https://www.tensorflow.org/install/pip#windows-wsl2)

### 3. เปิด Jupyter Notebook

เปิดจาก Anaconda Prompt ที่เปิดใช้งาน Environment ในขั้นตอนที่ 2 ไว้แล้ว

```bash
jupyter notebook
```

เลือกโฟลเดอร์โปรเจกต์แล้วเปิดไฟล์ `.ipynb` ที่ต้องการ หรือสร้าง Notebook ใหม่ สำหรับ Week 3 ให้เปิด `Week3-Fer2013Classification.ipynb` แล้วเลือก **Kernel → Change Kernel → Python (Projectname)** หากใช้วิธี B

เมื่อเปิด Anaconda Prompt ครั้งถัดไป ให้รัน `conda activate Projectname`ก่อนเปิด Jupyter ทุกครั้ง

### 4. ตรวจสอบ GPU ก่อนฝึกโมเดล (เฉพาะวิธี B)

รันโค้ดนี้ในเซลล์แรกของ Notebook หลังเปิด Kernel ใหม่

```python
import tensorflow as tf

print("TensorFlow:", tf.__version__)
print("GPUs found:", tf.config.list_physical_devices("GPU"))
```

หากแสดงเวอร์ชัน `2.10.1` และพบ `GPU:0` ในรายการ แสดงว่า TensorFlow ตรวจพบ GPU แล้ว

| อาการ | วิธีแก้เบื้องต้น |
| --- | --- |
| ไม่พบ Kernel ที่ต้องการ | รันคำสั่งเพิ่ม Kernel ในวิธี B แล้วเปิด Jupyter ใหม่ |
| แสดง `GPUs found: []` | ตรวจสอบ `nvidia-smi` และ Kernel ที่เลือก แล้วเปิด Jupyter ใหม่จาก Prompt ที่รัน `conda activate Projectname` แล้ว |
| หน่วยความจำ GPU ไม่พอ (OOM) | ลด `batch_size` จาก 32 เป็น 16 หรือ 8 แล้ว Restart Kernel และรันใหม่ตั้งแต่ต้น |

## เอกสารอ้างอิงการติดตั้ง

- [TensorFlow — Windows Native](https://www.tensorflow.org/install/pip#windows-native)
- [TensorFlow — ตารางเวอร์ชัน Python, CUDA และ cuDNN ที่ทดสอบบน Windows](https://www.tensorflow.org/install/source_windows#gpu)
