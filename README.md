[![Telegram](https://img.shields.io/badge/Telegram-Contact-blue?style=flat-square&logo=telegram)](http://t.me/monstr_m1nd)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-purple?style=flat-square&logo=instagram)](https://www.instagram.com/httpx.mrmonsif/)
[![Facebook](https://img.shields.io/badge/Facebook-Connect-1877F2?style=flat-square&logo=facebook)](http://facebook.com/https.monsifhmouri)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/monsifhmouri/)
### PyInstaller EXE Analysis Toolkit

This repository provides a simple workflow to extract and analyze Python executables (`.exe`) built with **PyInstaller**
It allows you to unpack the executable recover compiled Python files and decompile them back into readable Python source code for analysis and educational purposes.

This project is intended for **learning security research malware analysis and recovery of lost source code**

---

### Features

* Extract files from PyInstaller-built executables
* Recover `.pyc` and `.pyz` archives
* Decompile `.pyc` files back to readable `.py`
* Works on Windows
* No PyInstaller installation required

---

### Requirements

* Python **3.7 – 3.11**
* Windows OS
* `pyinstxtractor.py`
* `pycdc.exe` (Python bytecode decompiler)

Optional Python libraries (only if the extracted project needs them):

```
aiohttp
requests
colorama
cryptography
```

Install if needed:

```bash
pip install aiohttp requests colorama cryptography
```

---

### Usage (From Scratch)

#### 1 Place Files

Put the following files in one folder:

* `pyinstxtractor.py`
* `pycdc.exe`
* Target executable (example: `app.exe`)

---

#### 2 Extract the Executable

```bash
python pyinstxtractor.py app.exe
```

This will create:

```
app.exe_extracted/
```

---

#### 3 Locate .pyc Files

```bash
dir app.exe_extracted\*.pyc
```

---

#### 4 Decompile .pyc to .py

```bash
pycdc.exe app.exe_extracted\main.pyc > main.py
```

---

#### 5 Review or Run the Code

```bash
type main.py
python main.py
```

-----

## الشرح بالعربية

### أداة تحليل ملفات exe المصنوعة بـ PyInstaller

هذا المشروع يوفّر طريقة بسيطة لاستخراج وتحليل ملفات **exe** المكتوبة بلغة Python والمجمّعة باستخدام **PyInstaller**.
يسمح لك بفك البرنامج، استخراج ملفات Python المترجمة، ثم إرجاعها إلى كود Python قابل للقراءة.

موجّه لأغراض:

* التعليم
* التحليل الأمني
* تحليل البرمجيات الخبيثة
* استرجاع كود مفقود

---

### المتطلبات

* Python من الإصدار 3.7 إلى 3.11
* نظام Windows
* ملف `pyinstxtractor.py`
* أداة `pycdc.exe`

مكتبات اختيارية (حسب البرنامج المستخرج):

```
aiohttp
requests
colorama
cryptography
```

---

### طريقة الاستخدام من الصفر

1 ضع الملفات في مجلد واحد
2 شغّل الأمر:

```bash
python pyinstxtractor.py program.exe
```

3 سيتم إنشاء مجلد:

```
program.exe_extracted
```

4 فك ملفات `.pyc` إلى `.py`:

```bash
pycdc.exe file.pyc > file.py
```

5 اقرأ أو شغّل الكود الناتج

---

### ملاحظات

* الكود الناتج ليس مطابقًا 100٪ للأصلي
* بعض البرامج محمية أو مشفّرة
* يفضّل استخدام نفس إصدار Python الذي صُنع به البرنامج
