# **[Incremental Game]**

# **Content Version History**

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| 12-09-2021 | 0.1 | Caroline Blessica | Pembuatan Incremental Game |
| 02-09-2021 | 0.2 | Caroline Blessica | Penambahan fitur: local save dan load |
| 03-10-2021 | 0.3 | Caroline Blessica | Pengimplementasian firebase : cloud save dan load |

# **Table of Content**

# **1 Introduction**
Incremental Game yang biasa disebut juga dengan game clicker, game mengklik (di PC) atau game tapping (di game handphone/mobile), adalah video game yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. "Grinding" ini menghasilkan mata uang dalam game pemain yang dapat digunakan untuk meningkatkan tingkat perolehan mata uang.Di beberapa game, bahkan mengklik menjadi tidak perlu di beberapa titik, karena game tersebut dimainkan sendiri, termasuk saat pemain tidak ada, maka game ini disebut idle.

## ***1.1 Purpose & Objective***
Incremental game ini ditujukan kepada casual player yang biasa bermain game-game simple yang tidak merepotkan, game clicker seperti ini cocok untuk player yang ingin bermain game fun dan simple di sela-sela waktunya yang sibuk. Game ini mengajak player untuk mengumpulkan gold agar dapat mengupgrade resource mereka, upgrade tersebut dapat membuat gold player lebih cepat terkumpul per detik/ per tap.

## ***1.2 Project Scope***
Fitur-fitur yang terdapat dalam game ini : 
1. Resource berupa gold
2. Auto Collect System
3. Unlock Resource
4. Upgrade Resource level
5. Achievement
6. Save dan load lokal
7. Save dan load ke firebase

# **2 Technical Overview**
## **2.1 Target System Requirements**
**Platform/OS**: Android 4.1 ‘Jelly Bean’ API Level 16
<br>**RAM**: 512MB

## ***2.2 Tools Used***
|**Users**|**Tool**|**Use**|
|-----|----|----|
|Programmer|Java SDK|**jdk_v1.8.0 and jre_v1.8.0**|
|Programmer|Unity|**Ver 2018.3.3f1**|

## ***2.3 Engines & Middleware***
Incremental game ini dibuat dengan Unity game engine 2D dengan implementasi firebase dan analytics.

## ***2.4 File Format***
|**File Type**|**Extension**|**Description**|
|---|---|---|
|**Sprites**|.png|Image used in game|
|**Code Script**|.cs|Game script|
|**Audio (BGM)**|.mp3|Audio for BGM|
|**Audio (SFX)**|.wav|Audio for SFX|

## ***2.5 Technical Code***
### **2.5.1 Technical Spesification**
|**Type**|**Description**|
|---|---|
|**Platform**|Android Mobile|
|**Programming Language**|C#|

# **3 Technical Feature**
## ***3.1 Fitur Auto Collect System***
Player harus mengumpulkan dengan cara mengklik agar mendapatkan gold untuk mengupgrade resource. Karena cara mendapatkan gold dengan mengklik, player dapat merasakan lelah atau bosan karena harus terus menerus mengklik agar dapat terus lanjut bermain.
### **3.1.1 Solusi**
Menambahkan fitur auto collect system agar dapat tetap mengumpulkan uang walau tidak terus menerus mengklik. Dengan menambahkan fungsi untuk mengaktifkan fitur auto collect yang ada pada script GameManager, kemudian dipanggil pada Update, sehingga gold akan terkumpul secara otomatis setiap detiknya pada saat game dimainkan. 
## ***3.2 Local Load and Save***
Feature untuk load and save pada sistem Lokal
### **3.2.1 Solusi**
Save dari lokal menggunakan serialisasi berbentuk JSON dengan script sehingga dapat digunakan untuk menyimpan value-value penting untuk digunakan dengan sistem. Value menggunakan System.Serializable supaya object dapat diserialize menjadi string untuk disimpan lalu dideserialize kembali menjadi object agar dapat diload
## ***3.3 Cloud Load and Save***
Feature untuk load dan save pada Cloud
### **3.3.1 Solusi**
Save dengan Cloud menggunakan firebase,memerluka package firebase yang akan didownload terlebih dahulu pada firebase yang diregister, lalu menggunakan api yang ada akan men-retrieve data sesuai dengan id user 
## ***3.4 Firebase Event Analytic***
### **3.4.1 Solusi**
Analytics memiliki Event dan User Properties. Event sebagai data atau history ketika pemain melakukan sesuatu yang memberikan informasi kepada pengembang, seperti ketika pemain naik level, membuka fitur, menerima item, dll. Sedangkan karakteristik pengguna adalah ciri atau atribut yang diberikan kepada pemain seiring dengan kemajuan pemain dan lebih sering diaktifkan, dibandingkan dengan peristiwa yang hanya terjadi sesekali. Misalnya, jumlah emas yang dia miliki atau total pengeluaran pemain emas. Properti pengguna dapat digunakan sebagai filter laporan untuk analisis data.

# **4 Technical Design**
## ***4.1 Class Diagram***
<img src="https://github.com/hoetato/Incremental-Game-with-Firebase/blob/main/diagram/class-diagram-incremental-game-Page-1.drawio.png" alt="Class Diagram" width="1080"><br>
## ***4.2 Activity Diagram***
<img src="https://github.com/hoetato/Incremental-Game-with-Firebase/blob/4cf0cb43a2b2aa318a19843ed69f29f6bcf77ffd/diagram/Untitled%20Diagram.drawio.png?raw=true" width="1080"><br>

# **5 Administrative Data**
## ***5.1 Firebase***
|**Package Name**|**Project Number**|**App ID**|
|---|---|---|
|com.hoetato.Incrementalgame|579508842332|1:579508842332:android:f5ac7b5bdd3a0042e65b99|

# **6 Reusable Codes**
## ***6.1 Modul User Progress Data**
### **6.1.1 Description**
Modul ini berguna untuk menyimpan progress player dengan menentukan apa yang ingin disimpan. Modul ini terdiri dari class UserProgressData.cs

### **6.1.2 How to Use**
Cara modul ini bekerja adalah dengan menentukan progress apa yang akan disimpan, lalu deklarasikan variabel dalam class UserProgressData. UserProgressData dipanggil lalu buat objek baru dari class tersebut. Tujuan dibuatnya objek tersebut agar dipakai sebagai objek yang berisi data progress permainan player.


## **6.2 Modul User Data Manager**
### ***6.2.1 Description***
Modul ini berguna untuk merapihkan dan mengatur data progress player pada UserProgressData. Modul User Data Manager akan mengatur progress user yang akan disimpan dengan cloud. Modul ini terdiri dari class UserDataManager.cs

### **6.2.2 How to Use**
Cara modul ini bekerja yaitu dengan membuat key dalam class yang berguna sebagai key data. Kemudian digunakan pada modul pengatur gameplay pada modul lalu ganti variabel progress pemain yang ingin disimpan dengan UserDataManager.

## ***6.3 Modul Analytics***
### **6.3.1 Description**
Modul ini berguna untuk menyimpan history event dan user properties. Developer menggunakan data atau history player untuk melakukan analisa oleh karena itu disimpanlah history event. Selama player bermain game ini, ada atribut yang melekat pada progress player yaitu User Properties. Untuk pemanggilan command User Properties lebih sering ditembakan daripada event yang tidak sering.

### **6.3.2 How to Use**
Cara modul ini berkerja yaitu dengan menambahkan fungsi event dan properti ke dalam class AnalyticsManager sehingga event dan property tersebut dapat ditembakkan, kemudian class AnalyticsManager ditambahkan ke dalam method di class lainnya yang mengandung event dan juga user properties.

# 7 Other Notes
*Notes lain yang perlu dicatat dalam project yang ada.*

