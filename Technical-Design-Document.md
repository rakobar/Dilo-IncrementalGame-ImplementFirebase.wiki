# **Technical Design Document**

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
- Achievement / Pencapaian saat dengan Syarat Resources Terbuka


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
| Platform : | Android Mobile |
| Programming Language : | C# |
| Operating System Version : | Android 5.1 With API Level 21 |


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

1.
# **Technical Design**

**4.1 Class Diagram**
![](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R7Z1bc6M4Fsc%2FjauyD0lxMb48OnY6ndn0dradrul%2BSilYsanGiAU5iefTrwQSxnBwbDcSO7Wa6qoxMhCj%2Fw9xdC6i507X77cJildfyAKHPcdavPfcWc9x7NHAYf%2FjLdu8ZWQN8oZlEizETruGefAXFo2WaN0EC5zu7UgJCWkQ7zf6JIqwT%2FfaUJKQt%2F3dXki4%2F1djtMS1hrmPwnrrn8GCrsRVeNau%2FTMOliv5l21LfLNGcmfRkK7QgryVmtybnjtNCKH5p%2FX7FIe882S%2F5Md9avi2%2BGEJjugxB4Tf7c2s%2F%2FmP%2BZ%2F0dvufu9G%2FZ39cX9riNK8o3IgrvkVr%2FAVF7MIS8cPpVvZG%2BhasQxSxresXEtG5%2BMZm2ygMlhH77LOfw450r19xQgPWkRPxBSUxa%2FVXQbi4R1uy4T86pcj%2FJbeuVyQJ%2FmKnRaE4J%2Fs6oYIJZ7C3x5wfyZot1prglO3zIHvCrjR9Qe97O96jlIoGn4QhitPgubiMNUqWQXRNKCVrsZPoIXY5%2BL2x7%2B1CUXYrYLLGNNmyXcQBfcHAdn%2FzbUeUMxRtqxJNQ3kXIEHxsjjzTmj2QWh9gu5Ov6Z7z2FXak02lExZr7B76QEnXEx%2Bg1Q5YD1BM30S8guz3QkTfBaRHIwgDCtNko0Qv9BGMtIY%2BUG0vM%2F2mfV3Ld9Eh%2FAmwo59CbPbaBUsFjjiqhKKKMol5HrFJIho1mHeNfvHunBqXXk9j%2F3wKdu2d9vsH989oVMSsWtBQaYmZny8Yc7IcdIfuLHqQAgCnMFxBMj9WgfAdUAApk5vYj1ydfdQuIteiIGgbQg8p2sI6qN%2FFYJb9sA06qtQfzjqWn3rgPoJitIXkqzZ91PWmXfMvjIItI2AbfU7ZsAZN9gBjygWI4D49JDgF%2FRsGGidAfdIY1AdA6PmceAbTsmGmYGsW5jCzBZgc4Ki0SChCAmva%2BvQGR73aJAkpGLyZVBoG4VR1zaiPHHtCTGPk4DirO9mJRREsyGh7Rmj1bW96HgNJJQeEi%2FBskZEmrenhonWmXC7th%2FdAw8K1sOIG5Bz9IpnOERbA0D7bqSujUe3aQKxIBvel471RFnHhtyPYPRvXf9R15aie2DyMNksAjLPngE9HqEJok8%2Fit4wGLSHgWt3bSW6dSvxMofgPmDX7gxC3gHQbHKwzLvGekI%2BDV5xYTUYTFrHxO3ahHRdABNnj5HC8bQDgwoPFCGhgaJ1KAad25D1ecXlvgX55OdhqDn2SWTMiPYZGHduRtbj0VUGUjmNmJKNSDEwJLRNQt%2Fu2qC064%2BImsxhkMmXyyzTcuyzNF4ztUK8E%2FWRaz67tGvCu3XhXUDkED3j8IGkAQ0IP3%2BS71sRvzt9%2B0daiiNV8kI3umPNeabPxT%2FYp5474V%2BTwIzz7avvdT3O92ED8Hu8QBQb%2FVXrP%2Bx6dJfDTz3vbLHgLqKL3G1kQFCceWR17TDo11OP%2BECwSz3MbX0zJCjPQevaJyCTYWtDgmDhevuI4otX9okk7OkxLeLPBg3FaHhdewb6sLF4i%2BnXZJpgZjIIb1FpmCj8RwaHlnEYdW48Qo6izHSYhGHhNzaPDMUgDKzOrUgo2sAmkSvy9i%2BmrkTBkKCaBFlF0B0J9fBzZkausP9rF21KjWtBOQpe13bkEHIcAulJkgPWPxvf2AntkzDq2mz06jMKKPJcEd7UNjZRcLi2sQgeHShuHAPyFz6I9vWHy5oc63rDLj0qDQmywYwBJ44BngUzcaC8EWJA3RDQlLV8t87qWQsCxLYBoF0AoNJGvQA0JSuLqiap%2FwynSRBnwToDQcsQQBWOeiGAs5NrEHyPlwlaZBMFQ0HbFIBFjnoxgHNUHYtWMIhC4v8yFCihACpz1EsBnKmeJRlxL%2BJesvIz5bnKhoK2KYAqG7VSMIDijpKBmqfgyRefDAgtgwDVNeoFoe4k4J5D3gVM9yBa8Cs2GYbtTw2hOka9ysM5SEL5EL9ik2bevuxQqaJe2Z0GK%2FA5qyuw7tLc%2FsMmOqDAH9S59QepX5HZpBWfrS9Uhwjpqyqt2IPHdJNWrEX9cedje9NyhnNMc2P%2BInu8T2tGvmFDLRuu0%2FXIP2jyBPM0sg2NN%2BUBQlatGwxaxqDf%2BcS%2FyRfMMCj5fw0L6lkYdj73b4oOchYKJ7BBQT0K486dAU2xATEm3HN3gLEgFXPQdzq3IJvWscnHA5NSqosEqERRKwkyVQ2aS0gPkcFANQZQpaJeDKBpQ0VmHC0m%2FB0TOyVXdC0T%2FPB7QH%2BUPv%2Fk3c%2F6Nd%2Bayby9bGMrNyL203%2BUN0pH8c3dYdmWPC7%2FZXhRe5dFJYmP%2Ffo8wtl83XJFN4qSJT6kYO5PrStYUswDBJNtCQ4RX%2B9n79dBKoq%2F8EByB33xRoX9rENXehjlKcQStflROxZqJ3KHlRM5lRPlHVE7UQZVcdm%2FwVndFp34q4CZHWumnclXVZ6v6g0AG9QFyK2R0d5Y0zQ33U9KQP6rSUo441mT32InJatC%2Bit71IzqFgd3XpcXWn6KSfw9LrUYCNqFAEpY1QsBXBAvMhWF%2FqawVYH0UJqqXunhMudi5atMe17cONskyKQqq2AATFLVC8GhpRH54piFTZg3GQJaJgBKUNVLgHPiMCAXwjMstM0ClKaqlYUh5JauyGzSVc7WF8o%2BhfRVla4yhMvWzTJoeuSHljvVO9Q3Rp0yB3PJAWRgUD37h1Y81QsDvKwNf9KXQHjgT39Dg2oaoPVR9dLQlJtQYmHG%2BrUAwQ9RahbLV%2BAV7Nwt0OgV3pHwuI1xQQKONsYz2D4IUHarXhCg3ISKzH%2B7UGRXgUPX3g%2F%2FDKrvWD86cDj%2B4ESKA4fjetTgEcWTBKMaHCZUeCKK4gCnEmQeAcnM9gBi1VE0FIybFrn6GmWg4WRG3iJpJhob8awHwvjkxW1ACJQ9D8b1eEHTqqfmzj%2Fxzj%2F1Trdl6Un7KjfVLRTvVYzfUPQYrE1e8hm3eP9%2F%2FBZvSkeVL2U3kWAFsgNJAHplt626UbcXA2Kd%2F2bueSXiA2kAmu95yPNjYj4tyQtF%2BEF9VcV8xnV3zmVmuN9EvBeNa1c1AMBLUnWP7nCOlwn76QEAeP2p5hH%2BiKj%2BYUde4ZTb%2BeF%2B9spuONgpJx2A1tVoNC45AaVDsMEFyDYecMKsjWyC2HalgVyw%2B8NKg6b5uB6Hoe3tO4GG4zMdhoXTuOlEih2GtlxwuUP87P6oV%2FZBjwfO3wPBhqFFD4KOZV%2F1%2B95w5Nqu47nyMSI5Orf0xal4sEeubiDr3szvKU54ePMLitDSVL205sq%2BrMY9PGhBLnCZfludPQQnPvvcMshkT5gpwj48fPt6%2B%2B1mPn%2F6581PYxed%2FsKG%2FD47qQBG7zt%2FraZQNx8OHhKyZPdNKrIe5KYBoXUQoCIYzSAcUXVrfCBnCwyVumh9%2B7PVlN10T9DiU0LW94TJY6bCqkGA1uvTfKc3pcBKEqYh2Swu5tuU4vXVxOd31A6Lu5tos8YJoqRuIho6fpcOyFWmG4%2BmANgcveILvmSrGSNUUwD4yzRTIOcsJQpuMX3MpqXZ%2BDBnAwCbJ5YeGKLlG37B7Pp9EyhTAMbg2KmjOjCaXvH1GaXFWk2sS3Zc5Ks8GxbaZgGqpdHMQt2tOYlQuGXapMaN1LIbyRkNr8Qc7cD7%2FhyvDoBd9S62SABcQXNPljevvIZqLhxJU9aPKHMlG%2BPht18C6hwcFyCfEkSFwmGhyafEsBCLO%2BZ05CtD7z0sDBRKoID8S5qhaJ51LvPay4IJQ4NiGiBnlGYaGieZmArPc8yFwumFjEVM8w8mwV4lGeBqLJrROCIZ78hYee%2Bk%2BqlzarXyX9ZKRLzwy30YEu97sIZ6QuKj8dV4YO3%2B6%2B%2FZpENvfGXJecGpYfGuo%2BJO3enx%2F4GefezSo27D8KEHvctKHs9Arh19KmjeB%2BdRDlrdicKd7%2BypYpYdVTBzHlZnzq4FTJ0tcOqsLCAnx5bK1Pl6w64%2B6vH34fGA3LPYNJbOqZbOB3Vm0DQZIkCdoePAvpMdAD73s18bANQAAE2JNQMAlRRXdDYpF2cLDM1yIYHVjfBNKRfm5XhaAIBSLTTf4XCa5RzTfFi%2F4%2BYa8rOeNaF1HUyACRaaoei%2BFkXOLLNKlCtrODw401RcClDcJR%2FOPhtDopqmn9U6kv65BSnsmmvBvNZqUthmQggt756gePWFLDDf478%3D)
**4.2 Activity Diagram**

1.
# **Administrative Data**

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
| Google Store Account | - | - |
| Apple Dev Id | - | - |
| Username | - | - |
| Password | - | - |