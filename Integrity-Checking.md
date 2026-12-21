# Integrity Checking in Linux

## ขั้นตอนการทดลอง

### 1. สร้างไฟล์และเขียนข้อความลงในไฟล์

```bash
echo "Hello Linux" > Phudit.txt
```

### 2. แสดงเนื้อหาภายในไฟล์

```bash
cat Phudit.txt
```

**ผลลัพธ์**
```text
Hello Linux
```

### 3. ตรวจสอบค่า Hash ก่อนแก้ไขไฟล์

```bash
sha256sum Phudit.txt
```

**ผลลัพธ์**
```text
e146847ece1962adcf2bf2ef6f68b8e9a8c97195ea7d43f93b5cfe5df4240d58  Phudit.txt
```

### 4. แก้ไขเนื้อหาภายในไฟล์

```bash
echo Phudit > Phudit.txt
```

### 5. แสดงเนื้อหาหลังแก้ไขไฟล์

```bash
cat Phudit.txt
```

**ผลลัพธ์**
```text
Phudit
```

### 6. ตรวจสอบค่า Hash หลังแก้ไขไฟล์

```bash
sha256sum Phudit.txt
```

**ผลลัพธ์**
```text
2fa5d8f1a05b59c071afaaf1be69342d5ce4ec879f816700549c68959452cb76  Phudit.txt
```

![Integrity-Checking](./images/Integrity-Checking.png)
