Welcome to the Incremental-Game-Firebase wiki!
# Technical Design Document
[Incremental Game]

## Content Version History
| Time  |ver|author|changes|
| ------------- | ------------- | ------------- | ------------- |
| 06-10-2021  |0.0 |   wisnu b.|Initial document|
| 06-10-2021  |0.1  |wisnu b.|modifier|

## Table of content

## 1 Introduction
Incremental game, juga dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah video game yang alur permainannya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. "grinding" ini menghasilkan mata uang dalam game pemain yang dapat digunakan untuk meningkatkan tingkat perolehan mata uang.

### 1.1 Purpose & Objective
Incremental game dibuat dengan tujuan menaysar daripada pemain casual yang bisa bermain game disela-sela aktivitas atau kegiatan lainnya. Game berobjektif untuk mendapatkan mata uang atau koin sebanyak-banyaknya dengan melakukan tap atau klik berkali-kali.

### 1.2 Project Scope
Game ini bermuatan fitur sebagai berikut :
* Kemampuan pemain untuk mendapatkan mata uang atau koin melalui aksi tap atau klik
* Kemempuan menammbahkan koin secara otomatis
* Fitur untuk upgrade bagi pemain agar bisa mendapatkan koin lebih banyak
* Fitur save local dan cloud

## 2 Technical Overview
### 2.1 Target System Requirement
* Platform/OS : Android 4.1 API level 16
* RAM : 512MB

### 2.2 Tools Used
|User|Tool|Use|
| ---------- | --------- | --------- |
|Prog|Unity|2018.3.3f1|
|Prog|Java SDK|JDK & JRE 8|
|Prog|Firebase|-|

### 2.3 Engine & Middleware
Game ini dibuat dengan menggunakan engine Unity 2D dan basis Database-nya mengunakan Firebase

### 2.4 File Format
|Type|Extension|Deskripsi|
| ---------- | ---------- | -------------------- |
|Asset|.png|asset gambar dalam game|
|Code|.cv|code C# dalam game|

### 2.5 Technical Code
# 2.5.1 Technical specification
|Type|DEskripsi|
| ---------- | --------- |
|Platform|Android|
|Programming langeuange|C#|

## 3 Technical Feature
### 3.1 Unlock Resource
Kondisi dimana ketika koin sudah memcukup julmah tertentu lebih besar dari harga resource tertentu, pemain bisa membuka atau unlock resource tersebut.

### 3.1.1 Implementasi 1 - Active/Deactive game object
Setiap Resource unlock merupakan game object sehingga ketika salah satu game object tersebut active maka akat terunlock karena mewaliki resource tersebut.

### 3.1.2 Selected implementation
Fitur unloack resoruce mengunakan implementasi 1 karena mudah dalam impelentasi.

### 3.2. Tap to Collect Gold
Player dapat men-tap gambar koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.

### 3.2.1. Implementation 1 – Tap Area
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.

### 3.2.2. Selected Implementation**
Dengan menggunakan Tap Area maka player dapat tap dimana saja asal didalam Tap Area tersebut.

### 3.3. Auto Collect Gold
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

### 3.3.1. Implementation 1 – Game Manager
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager

### 3.3.2. Selected Implementation
Selected Implementation mengunnakan Implementation 1 karena cara tersebut yang tersedia sejauh ini.

### 3.4. Save data local
Load data dari storage local.

### 3.4.1. Implementation 1 – playerPrefs
Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

### 3.4.2. Selected Implementation
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### 3.5. save data cloud
Load data dari storage cloud

### 3.5.1. Implementation 1 – FireBase
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

### 3.5.2. Selected Implementation
Selected Implementation mengunnakan Implementation 1 firebase karena cara tersebut yang tersedia sejauh ini.

## 4 Technical Design
### 4.1 Class Diagram
![](https://github.com/Wicchio/Incremental-game-firebase/blob/main/Diagram%20kelas.jpg)
### 4.2 Activty Diagram
![](https://github.com/Wicchio/Incremental-game-firebase/blob/main/Diagram%20aktivitas.jpg)

## 5 Administrative Data
### 5.1 Firebase

## 6 Other Note