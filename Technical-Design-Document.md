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

## 2.2 Tools Used
|User|Tool|Use|
| ---------- | --------- | --------- |
|Prog|Unity|2018.3.3f1|
|Prog|Java SDK|JDK & JRE 8|
|Prog|Firebase|-|

## 2.3 Engine & Middleware
Game ini dibuat dengan menggunakan engine Unity 2D dan basis Database-nya mengunakan Firebase

## 2.4 File Format
|Type|Extension|Deskripsi|
| ---------- | ---------- | -------------------- |
|Asset|.png|asset gambar dalam game|
|Code|.cv|code C# dalam game|