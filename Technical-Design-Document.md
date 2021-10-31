# **Incremental Game**

**Content Version History**

| **Time** | **Version** | **Author** | **Changes** |
| --- | --- | --- | --- |
| 02-10-2021 | 0 | Ahmad | Initial Commit(gitattribute,gitignore) |
| 03-10-2021 | 1 | Ahmad | Uploaded Incremental Game (With Local Save) |
| 03-10-2021 | 1 | Ahmad | Update Project Setting |
| 03-10-2021 | 1 | Ahmad | Created README.md |
| 03-10-2021 | 1 | Ahmad | Added Build APK Local Save &amp; With Firebase |
| 03-10-2021 | 1 | Ahmad | Update README.md |
| 03-10-2021 | 1 | Ahmad | Mengabaikan file besar dari Firebase(FirebaseCppApp-8.3.0) |
| 03-10-2021 | 1 | Ahmad | Delete Build Apk &#39;With Firebase&#39; |
| 03-10-2021 | 1 | Ahmad | Update README.md |
| 03-10-2021 | 1.1 | Ahmad | Fixing Error &amp; Update Load/Save Cloud |
| 03-10-2021 | 1.1 | Ahmad | Update GameManager.cs |
| 03-10-2021 | 1.1 | Ahmad | Added Incremental Game – Cloud Save.apk |
| 03-10-2021 | 1.1 | Ahmad | Update JSON file (Google-Service) |

# **1.Introduction**

Incremental Game Merupakan sebuah game tap-tap dimana player bertujuan untuk mengupgrade setiap resource yang ada di dalam game tersebut untuk memajukan _progress-_nya.

  1.1 **purpose &amp; Objective**

Incremental Game ditargetkan untuk pemain casual, terutama pemain yang mageran untuk mengejar target yang sulit di dalam game – game lain

Target utama dari game ini yaitu menekan koin yang ada di layar untuk memperkaya pemain.

  1.2 **Project Scopes**

Pada game ini akan di implementasikan fitur – fitur berikut :

- Upgrade &amp; Unlock Resources
- Auto Collect Coin
- Achievement / Pencapaian


# **2. Technical Overview**

  **2.1 Target System Requirement**

**Platform** / Operating System (OS) :

- Android 5.1 With API Level 21

**RAM** : 512 MB

  **2.2Tools Used**

| **Users** | **Tools** | **Use** |
| --- | --- | --- |
| Programming | Java Development Kit | jdk &amp; jre ver. 1.8.0\_111 |
| Programming | Unity | Ver. 2018.3.3f1 |
| Programming | Unity : Android Support | Ver. 2018.3.3f1 |
| Programming | Firebase : Analytics &amp; Storage | Ver. 8.3.0 |
| Programming | Visual Studio Community 2019 | Ver. 16.11.1 |

  **2.3 Engine &amp; Middleware**

Game ini akan dibuat dengan menggunakan Game Engine Unity2D

  **2.4 File Format**

| **File Type** | **Extension** | **Description** |
| --- | --- | --- |
| Assets | .png | Image used in game |
| Code Script | .cs | Game Script |
| Sound FX | .mp3 | Audio used in game |
| Build | .apk | Standalone Apps For Android |
| Code Script | .JSON | Used for implementation game to Firebase |

  **2.5 Technical Code**

| **2.5.1 Technical Specification** |
| --- |
| Platform : Android Mobile |  |
| Programming Language : C# |  |
| Operating System Version : Android 5.1 With API Level 21 |  |


# **3. Technical Feature**

**3.1 Upgrade Level**

Pada game tap-tap seperti ini dibutuhkan adanya peningkatan level agar koin yang didapat meningkat.

**3.1.1 Implementation – Button**

Didalam game ini akan ditambahkan Button lalu ditambah script agar button dapat di tekan, serta saat button di tekan makan menimbulkan peningkatan level, produktifitas koin, dan peningkatan koin yang diperlukan untuk upgrade.

**3.2 Unlock Resources**

Pada game ini akan ditambahkan fitur Unlock Resources lalu fitur ini akan diterapkan ke button, jadi button akan memproses Unlock jika memenuhi kondisi, dan kondisi tersebut terletak pada koin yang didapat, jika koin sudah sampai dalam jumlah yang telah ditentukan, maka ketika button di tekan akan memproses Unlock dan button terbuka, dan jika button telah terbuka akan menampilkan button yang terkunci, dan untuk membuka button yang baru saja tampil, sama prosesnya dengan button sebelumnya.

**3.2.1 Implementation – Script Unlock**

Ditambahkan script pada file script yang telah ada sebelumnya, beberapa script yang ditambahkan adalah :

- pengkondisian unlock resources

- ketika button terbuka, maka menampilkan button lain

**3.3 Achievement**

Pada game ini juga akan ditambahkan fitur achievement(Pencapaian), fitur ini akan diterapkan pada bagian Unlock Resources, dan fitur ini terpicu setelah melakukan Unlock Resource.

**3.3.1 Implementation – Pop Up Image**

Membuat UI untuk achievement, yang nantinya achievement ini akan muncul sebagai pop up. Setelah itu membuat script yang akan mengontrol munculnya achievement ini.

# **4. Technical Design**

**4.1 Class Diagram**

![](https://github.com/rezelion/Dilo-IncrementalGame-ImplementFirebase/blob/Main-Branch/TDD/Class%20Diagram.jpg)


**4.2 Activity Diagram**

![](https://github.com/rezelion/Dilo-IncrementalGame-ImplementFirebase/blob/Main-Branch/TDD/Activity%20Diagram.png)


# **5. Administrative Data**

**5.1 Server**

| **Item** | **Value** | **Note** |
| --- | --- | --- |
| Host IP | - | - |
| Domain Name | - | - |
| Username | - | - |
| Password | - | - |

**5.2 Database**

| **Item** | **Value** | **Note** |
| --- | --- | --- |
| Host IP | - | - |
| Domain Name | - | - |
| Server Username | - | - |
| Server Password | - | - |
| DB Username | - | - |
| DB Password | - | - |

**5.3 Other**

| **Item** | **Value** | **Note** |
| --- | --- | --- |
| Firebase | ahmadspade2014@gmail.com | Firebase Analytics & Storage |
| Google Store Account | - | - |
| Apple Dev Id | - | - |
| Username | - | - |
| Password | - | - |