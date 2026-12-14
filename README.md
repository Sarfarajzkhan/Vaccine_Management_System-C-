# 💉 Vaccine Management System (C++)

A console-based **vaccination record management system** written in C++ as a college minor project (Team AC/DC). It lets health workers register vaccinated people, track available vaccine doses and search records.

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![OOP](https://img.shields.io/badge/OOP-Classes-555?style=flat-square) ![File I/O](https://img.shields.io/badge/Storage-Binary%20File%20I%2FO-777?style=flat-square)

## ✨ Features
- 🔐 **Password-protected** login
- ➕ **Add records** — name, citizenship no., gender, age, profession, blood pressure, body temperature, address, mobile number, vaccine given
- 📋 **View all records** / list of vaccinated people
- 💉 **Vaccine stock tracking** — remaining doses out of a fixed stock (200), with add-stock options
- 🔍 **Search** by citizenship number, age, profession, gender or vaccine name
- 💾 **Persistent storage** using binary file I/O (`fstream`) in `vaccinetrial.txt`

## 🛠️ Concepts Used
- Object-oriented design (`Vaccine` class encapsulating patient data and operations)
- File handling with `fstream` (read/write of class objects)
- Menu-driven console UI

## 🚀 Build & Run
> Uses `<conio.h>` and `<windows.h>`, so it targets **Windows** (e.g. MinGW / Dev-C++ / Code::Blocks).

```bash
g++ myvacccinnnne.cpp -o vaccine
vaccine.exe
```

## 📁 Files
| File | Purpose |
|---|---|
| `myvacccinnnne.cpp` | Full source code |
| `vaccinetrial.txt` | Data file where records are stored |
