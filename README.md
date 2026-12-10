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

- Paper Model CNN: [Google Drive](https://drive.google.com/file/d/16VAadScSnakk8LG18jZd7s2OHFD6Itzh/view?usp=drive_link)
- Dataset: [FER2013 (Kaggle)](https://www.kaggle.com/datasets/msambare/fer2013)

## วิธีใช้งาน

### 1. ติดตั้ง Anaconda

- ดาวน์โหลดและติดตั้ง Anaconda: https://www.anaconda.com/download
- คู่มือการใช้งาน Conda: https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html

### 2. สร้างและตั้งค่า Environment

```bash
conda create --name Projectname python=3.11
conda activate Projectname
```
### ติดตั้ง tensorflow
```bash
pip install tensorflow
```
### ติดตั้ง jupyter
```bash
conda install jupyter
```
### ติดตั้ง numpy
```bash
pip install numpy pandas matplotlib scikit-learn
```
### ติดตั้ง opencv
```bash
pip install opencv-python
```

### 3. เปิด Jupyter Notebook

```bash
jupyter notebook
```

เลือกโฟลเดอร์ที่ต้องการและสร้างไฟล์ .ipynb ใหม่เพื่อเริ่มใช้งาน
